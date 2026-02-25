# Data Pipeline & Monthly Update Workflow

This page documents how hotel data flows from Accor's website into the Chrome extension, the monthly update process, and the data formats used for tracking changes over time.

---

## End-to-End Data Flow

```mermaid
graph TD
    subgraph "Step 1: Data Source"
        ACCOR[Accor Lounge Page<br/>all.accor.com/loyalty-program/<br/>user/hotels-lounge/index.en.shtml]
        HTML[HTML Table<br/>~309 hotels, all regions<br/>Name + Lounge Policy only]
    end
    
    subgraph "Step 2: Extraction"
        BM1[Bookmarklet 1<br/>Extract All Lounge Hotels]
        SCRAPE[Scrape HTML table<br/>Parse lounge policies]
        APIKEY[Capture API key<br/>via XHR intercept]
    end
    
    subgraph "Step 3: Enrichment"
        CATALOG[Accor Catalog API<br/>api.accor.com/catalog/v1/hotels]
        FUZZY[Fuzzy name matching<br/>norm function]
        ENRICH[Add: hotel ID, stars,<br/>reviews, amenities]
    end
    
    subgraph "Step 4: Storage"
        JSON[data/lounge/YYYY-MM.json<br/>14-field enriched records]
        DIFF[Monthly diff comparison<br/>Added / Removed hotels]
    end
    
    subgraph "Step 5: Extension Update"
        CONTENT[content.js<br/>EXECUTIVE_LOUNGE_HOTEL_IDS Set]
    end
    
    ACCOR --> HTML
    HTML --> BM1
    BM1 --> SCRAPE
    BM1 --> APIKEY
    SCRAPE --> FUZZY
    APIKEY --> CATALOG
    CATALOG --> FUZZY
    FUZZY --> ENRICH
    ENRICH --> JSON
    JSON --> DIFF
    DIFF -->|IDs of added/removed hotels| CONTENT
    
    style BM1 fill:#e63946,color:#fff
    style CATALOG fill:#457b9d,color:#fff
    style JSON fill:#2a9d8f,color:#fff
    style CONTENT fill:#264653,color:#fff
```

---

## The Accor Lounge Page

The source of truth is Accor's official page at `all.accor.com/loyalty-program/user/hotels-lounge/index.en.shtml`. This page contains two tabs:

**Tab 1 — "Hotels with a Lounge"** contains an HTML table with all ~309 lounge hotels worldwide. Each row shows the hotel name and its lounge access policy text. The table is fully embedded in the HTML — no API calls needed to load it.

**Tab 2 — "Hotels Offering Complimentary Breakfast"** loads via the Accor Catalog API. This tab is important because it triggers the API key to be sent in XHR headers, which the extraction bookmarklet intercepts.

The page has three dropdown filters (Region > Country > City) that only control CSS visibility — all data is present in the DOM at all times. This means a single extraction pass captures every hotel globally.

```mermaid
graph LR
    subgraph "Accor Page DOM"
        SELECT_R[Region Select<br/>data-continent attrs]
        SELECT_CO[Country Select<br/>data-country attrs]
        SELECT_CI[City Select<br/>class-based filtering]
        TABLE[".js-table-1-tbody tr"<br/>Hotel rows with city CSS class]
    end
    
    SELECT_R -->|provides| HIERARCHY[Geographic Hierarchy<br/>Region → Country → City]
    SELECT_CO -->|provides| HIERARCHY
    SELECT_CI -->|provides| HIERARCHY
    TABLE -->|hotel name + policy| ROWS[Hotel Data Rows]
    
    HIERARCHY --> ENRICHED[Enriched Record<br/>region + country + city + hotel]
    ROWS --> ENRICHED
```

---

## Extraction Process (Bookmarklet 1)

The extraction is performed via a bookmarklet — a JavaScript snippet saved as a browser bookmark. When clicked, it executes in the context of the Accor page.

### Phase 1: HTML Scraping

The bookmarklet first extracts all hotel data from the HTML table:

```javascript
// Build geographic hierarchy from select elements
var cs = document.getElementById('selectCity');
var co = document.getElementById('selectCountry');
var c2c = {}, c2r = {};
Array.from(cs.options).forEach(o => c2c[o.value] = o.getAttribute('data-country'));
Array.from(co.options).forEach(o => c2r[o.value] = o.getAttribute('data-continent'));

// Extract all hotel rows
var rows = document.querySelectorAll('.js-table-1-tbody tr');
rows.forEach(r => {
    var city = r.className.trim().split(/\s+/)[0]; // CSS class = city slug
    var country = c2c[city] || 'unknown';
    var continent = c2r[country] || 'unknown';
    var name = r.querySelector('td:first-child').textContent.trim();
    var policy = r.querySelector('td:nth-child(2)').textContent.trim();
    // ... store hotel record
});
```

Each hotel row uses a CSS class matching its city slug (e.g., `bangkok`, `ho-chi-minh-city`). The city-to-country and country-to-continent mappings are extracted from `data-country` and `data-continent` attributes on the `<select>` options.

### Phase 2: API Key Capture

The bookmarklet intercepts the API key by monkey-patching `XMLHttpRequest`:

```javascript
var apiKey = null;
var _oO = XMLHttpRequest.prototype.open;
var _oS = XMLHttpRequest.prototype.setRequestHeader;

XMLHttpRequest.prototype.open = function(m, u) {
    this._u = u; // store URL for filtering
    return _oO.apply(this, arguments);
};

XMLHttpRequest.prototype.setRequestHeader = function(k, v) {
    if (this._u && this._u.indexOf('api.accor.com') > -1 && k === 'apiKey')
        apiKey = v; // capture the key
    return _oS.apply(this, arguments);
};
```

After patching, it clicks the breakfast tab to trigger an API request, then captures the `apiKey` header value. This key is a Layer7 gateway token (36 characters, starting with `l7xx`) embedded in the page's JavaScript bundles.

```mermaid
sequenceDiagram
    participant BM as Bookmarklet
    participant XHR as XMLHttpRequest
    participant TAB as Breakfast Tab
    participant API as api.accor.com
    
    BM->>XHR: Monkey-patch open() and setRequestHeader()
    BM->>TAB: Click breakfast tab
    TAB->>API: GET /catalog/v1/hotels?label=COMPLIMENTARY_BREAKFAST
    API-->>TAB: Response
    Note over XHR: setRequestHeader intercepted!<br/>apiKey = "l7xx..."
    BM->>BM: API key captured ✓
    BM->>XHR: Restore original prototypes
```

### Phase 3: API Enrichment

With the API key captured, the bookmarklet enriches each hotel by searching the Accor Catalog API city-by-city:

```javascript
// For each city with lounge hotels:
var xhr = new XMLHttpRequest();
xhr.open('GET', 
    'https://api.accor.com/catalog/v1/hotels' +
    '?q=' + encodeURIComponent(cityName) +
    '&sort=name&range=0-100' +
    '&fields=results.hotel.name,results.hotel.id,' +
    'results.hotel.roomOccupancy,results.hotel.rating,' +
    'results.hotel.label,results.hotel.amenity.free',
    false); // synchronous request
xhr.setRequestHeader('apiKey', apiKey);
xhr.send();
```

The API returns all hotels in a city, and the bookmarklet uses fuzzy name matching to find the correct hotel and extract its ID:

```javascript
function norm(n) {
    return n.toLowerCase()
        .replace(/[öô]/g, 'o').replace(/[éè]/g, 'e')
        .replace(/[àá]/g, 'a').replace(/[üû]/g, 'u')
        .replace(/[ïî]/g, 'i').replace(/ç/g, 'c')
        .replace(/[^\w\s]/g, '').replace(/\s+/g, ' ').trim();
}
```

This normalization function handles accented characters common in Accor hotel names (e.g., "Mövenpick" → "movenpick", "Swissôtel" → "swissotel"). The matching then uses both exact and substring comparison.

---

## Hotel ID Resolution

```mermaid
flowchart TD
    A[Hotel name from HTML table] --> B[norm: normalize name]
    B --> C[Search API by city name]
    C --> D[norm: normalize all API results]
    D --> E{Exact normalized match?}
    E -->|Yes| F[Match found ✓<br/>Extract hotel ID]
    E -->|No| G{Substring match?<br/>norm_A contains norm_B<br/>or vice versa}
    G -->|Yes| F
    G -->|No| H[Unmatched ✗<br/>hotel_id = null]
    H --> I[Manual resolution needed<br/>~17% of hotels]
    
    style F fill:#2a9d8f,color:#fff
    style H fill:#e63946,color:#fff
```

The primary matching resolves approximately 83% of hotels. The remaining 17% fail due to name discrepancies between the lounge page and the API. Common patterns include different word ordering, spacing inconsistencies, and abbreviation differences.

### Backup Resolution: City-Search Method

For unmatched hotels, a backup bookmarklet searches each city on the booking website and inspects the DOM for `data-hotel-id` attributes:

```javascript
// Search the booking site for a specific city
var resp = await fetch('/booking/en/accor/hotels/' + citySlug);
var html = await resp.text();
var doc = new DOMParser().parseFromString(html, 'text/html');

// Extract all hotel IDs from search results
doc.querySelectorAll('div.result-list-item[data-hotel-id]').forEach(card => {
    var id = card.getAttribute('data-hotel-id');
    var name = card.querySelector('h2')?.textContent?.trim();
    // Match by brand keyword + word overlap
});
```

---

## Data Format

Each monthly snapshot is stored as `data/lounge/YYYY-MM.json` with 14 fields per hotel:

```json
{
    "metadata": {
        "extracted": "2026-02-01",
        "source": "https://all.accor.com/loyalty-program/user/hotels-lounge/index.en.shtml",
        "region": "all",
        "total": 309,
        "matched": 256,
        "unmatched": 53,
        "format": "[region, country, city, hotel_name, hotel_id, lounge_policy, min_age, policy_notes, stars, review_score, review_count, max_child_age, family_friendly, key_amenities]"
    },
    "hotels": [
        ["asia", "thailand", "bangkok", "Sofitel Bangkok Sukhumvit", "5213", "Guests aged 16...", "16+", "Time limits", "5", "4.3/5", "1205", "17", "", "pool, spa, restaurant"]
    ]
}
```

**Field Descriptions:**

| # | Field | Source | Example |
|---|-------|--------|---------|
| 1 | region | HTML select attrs | `"asia"` |
| 2 | country | HTML select attrs | `"thailand"` |
| 3 | city | HTML row CSS class | `"bangkok"` |
| 4 | hotel_name | HTML table cell | `"Sofitel Bangkok Sukhumvit"` |
| 5 | hotel_id | API enrichment | `"5213"` or `null` |
| 6 | lounge_policy | HTML table cell | `"Guests aged 16..."` |
| 7 | min_age | Parsed from policy | `"16+"`, `"0+"`, `"Any"`, `"?"` |
| 8 | policy_notes | Parsed from policy | `"Time limits"`, `"Adult req."` |
| 9 | stars | API | `"5"` |
| 10 | review_score | API (TrustYou) | `"4.3/5"` |
| 11 | review_count | API (TrustYou) | `"1205"` |
| 12 | max_child_age | API (booking data) | `"17"` |
| 13 | family_friendly | API (label) | `"yes"` or `""` |
| 14 | key_amenities | API (amenity.free) | `"pool, spa, restaurant"` |

---

## Monthly Update Workflow

```mermaid
graph TD
    subgraph "Day 1 of Each Month"
        A[Navigate to Accor Lounge Page] --> B[Run Bookmarklet 1:<br/>Extract All Lounge Hotels]
        B --> C[Wait ~3-4 minutes<br/>Progress bar shows status]
        C --> D[JSON copied to clipboard]
        D --> E[Create data/lounge/YYYY-MM.json<br/>Paste and commit]
    end
    
    subgraph "Comparison"
        E --> F[Compare with previous month<br/>Identify added/removed hotels]
        F --> G{Any changes?}
    end
    
    subgraph "Extension Update"
        G -->|Yes| H[Update EXECUTIVE_LOUNGE_HOTEL_IDS<br/>in content.js]
        H --> I[Bump version in manifest.json]
        I --> J[Commit and push]
        G -->|No| K[No action needed]
    end
    
    style B fill:#e63946,color:#fff
    style H fill:#264653,color:#fff
```

### Lounge Policy Parsing

The bookmarklet automatically parses each hotel's lounge policy text into structured fields:

```javascript
function parsePolicy(p) {
    if (!p || !p.trim()) return { age: '—', notes: '—' };
    var t = p.toLowerCase(), age = 'Any', n = [];
    
    // Check for no age restriction
    if (t.indexOf('no minimum age') > -1 || 
        t.indexOf('no age restriction') > -1 ||
        t.indexOf('children are welcome') > -1) {
        age = '0+';
    } else {
        // Extract age from patterns like "16 years old and above"
        var m = p.match(/(\d+)\s*years?\s*old\s*and\s*(?:above|older)/i) ||
                p.match(/aged?\s*(\d+)\s*and\s*(?:above|older)/i);
        if (m) age = m[1] + '+';
    }
    
    // Detect policy conditions
    if (t.indexOf('happy hour') > -1) n.push('Time limits');
    if (t.indexOf('accompanied') > -1) n.push('Adult req.');
    if (t.indexOf('charge') > -1) n.push('Fees');
    if (t.indexOf('contact') > -1) { age = '?'; n = ['Contact hotel']; }
    
    return { age: age, notes: n.length ? n.join('; ') : '—' };
}
```

This parser handles a variety of natural-language policy formats used across different Accor properties and normalizes them into two actionable fields: a minimum age requirement and policy notes flagging special conditions.

---

## Breakfast Hotel Tracking (Process B)

In addition to lounge hotels, the system tracks ~7,400+ hotels offering complimentary breakfast via a separate bookmarklet and data format:

```mermaid
graph LR
    subgraph "Breakfast Pipeline"
        BM2[Bookmarklet 2] -->|captures API key| API[Accor Catalog API]
        API -->|paginated requests<br/>100 per page, 7 regions| DATA[Breakfast JSON]
    end
    
    subgraph "API Query"
        Q["GET /catalog/v1/hotels<br/>?q={region}<br/>&label=COMPLIMENTARY_BREAKFAST<br/>&range=0-99"]
    end
    
    API --- Q
    
    style BM2 fill:#e63946,color:#fff
    style DATA fill:#2a9d8f,color:#fff
```

The breakfast data uses a simpler 7-field format since all data comes from the API (no HTML scraping needed):

```json
{
    "metadata": {
        "extracted": "2026-03-01",
        "source": "api.accor.com/catalog/v1/hotels?label=COMPLIMENTARY_BREAKFAST",
        "region": "all",
        "total": 7432,
        "format": "[region, brand, hotel_name, hotel_id, stars, review_score, review_count]"
    },
    "hotels": [
        ["asia", "Novotel", "Novotel Bangkok Sukhumvit 20", "9343", "4", "4.1/5", "892"]
    ]
}
```

---

## Key Limitations

**No API label for Executive Lounges:** The Accor API has a `COMPLIMENTARY_BREAKFAST` label but no equivalent for Executive Lounges. The lounge hotel list is only available from the HTML page, which is why the extraction process uses HTML scraping rather than pure API calls.

**~83% automated matching:** The fuzzy name matching algorithm resolves most hotels but fails on name discrepancies between the lounge HTML page and the API. The remaining ~17% require manual lookup via the backup city-search method.

**Manual monthly process:** The update workflow is entirely manual. A future improvement would be to automate it with a GitHub Action running Puppeteer on a cron schedule.

**Page structure dependency:** The extraction relies on specific CSS selectors (`.js-table-1-tbody`, `#selectCity`, etc.) and DOM attributes. If Accor redesigns the page, the bookmarklet code will need updating.

---

> 📖 **Previous:** [[Content Script Deep Dive]]  
> 📖 **Next:** [[API Integration & Hotel ID Resolution]]