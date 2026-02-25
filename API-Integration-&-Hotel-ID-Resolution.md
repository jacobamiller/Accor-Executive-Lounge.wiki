# API Integration & Hotel ID Resolution

This page documents the Accor Catalog API integration used during the monthly data extraction process, the hotel ID resolution strategies, and known name mismatch patterns.

---

## Accor Catalog API Overview

The Accor Catalog API (`api.accor.com/catalog/v1/hotels`) is a RESTful API protected by a Layer7 gateway key. It is not publicly documented but is used internally by Accor's own web pages.

```mermaid
graph TD
    subgraph "API Authentication"
        PAGE[Accor Lounge Page] -->|JavaScript bundles contain| KEY[API Key<br/>l7xx... 36 chars]
        KEY -->|sent as header| GW[Layer7 API Gateway]
        GW -->|authenticates| API[api.accor.com/catalog/v1/hotels]
    end
    
    subgraph "Key Capture Method"
        BM[Bookmarklet] -->|monkey-patches| XHR[XMLHttpRequest.setRequestHeader]
        XHR -->|intercepts apiKey header| BM
    end
    
    subgraph "API Capabilities"
        API -->|search by| Q[City/Region/Hotel name]
        API -->|filter by| L[Labels: COMPLIMENTARY_BREAKFAST,<br/>FAMILY_FRIENDLY, etc.]
        API -->|return| F[Hotel data: ID, name, rating,<br/>amenities, occupancy, etc.]
    end
    
    style KEY fill:#e63946,color:#fff
    style API fill:#457b9d,color:#fff
```

### Authentication

The API requires an `apiKey` header on every request. This key is embedded in Accor's JavaScript bundles and is not available via any public endpoint. The bookmarklets capture it at runtime by intercepting XHR headers when the breakfast tab triggers an API call.

### Available Endpoints and Parameters

**Base URL:** `https://api.accor.com/catalog/v1/hotels`

**Query Parameters:**

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `q` | string | Search query (city, region, or hotel name) | `bangkok`, `asia` |
| `sort` | string | Sort order | `name` |
| `range` | string | Pagination (0-indexed, inclusive) | `0-99`, `100-199` |
| `fields` | string | Comma-separated field paths to return | `results.hotel.name,results.hotel.id` |
| `label` | string | Filter by hotel label | `COMPLIMENTARY_BREAKFAST` |

**Required Headers:**

| Header | Value |
|--------|-------|
| `apiKey` | Layer7 gateway key (36 chars, `l7xx...`) |
| `Accept` | `application/json` |
| `Accept-Language` | `en` |

### Response Format

```json
{
    "results": [
        {
            "hotel": {
                "id": "5213",
                "name": "Sofitel Bangkok Sukhumvit",
                "brand": "Sofitel",
                "rating": {
                    "star": { "score": 5 },
                    "trustyou": { "score": 4.3, "nbReviews": 1205 }
                },
                "roomOccupancy": {
                    "maxChild": 2,
                    "maxChildAge": 17,
                    "maxAdult": 3,
                    "maxPax": 4
                },
                "label": ["COMPLIMENTARY_BREAKFAST", "FAMILY_FRIENDLY"],
                "amenity": {
                    "free": ["pool", "spa", "restaurant", "fitness", "bar"]
                }
            }
        }
    ]
}
```

### Available Hotel Fields

The API exposes a rich set of hotel data fields:

| Category | Fields |
|----------|--------|
| **Identity** | `id`, `name`, `brand` |
| **Rating** | `rating.star.score`, `rating.trustyou.score`, `rating.trustyou.nbReviews` |
| **Occupancy** | `roomOccupancy.maxChild`, `roomOccupancy.maxChildAge`, `roomOccupancy.maxAdult`, `roomOccupancy.maxPax` |
| **Labels** | `label` (array: `COMPLIMENTARY_BREAKFAST`, `FAMILY_FRIENDLY`, etc.) |
| **Amenities** | `amenity.free` (array: `pool`, `spa`, `restaurant`, `fitness`, etc.) |
| **Location** | `coordinates`, `contact` |
| **Info** | `description`, `openingDate`, `lastRenovationDate` |
| **Programs** | `loyaltyProgram`, `environment.ecoCertifications` |

**Critical Limitation:** There is no `EXECUTIVE_LOUNGE` label or field in the API. This is why the lounge hotel list must be scraped from the HTML page rather than queried via API.

### Pagination

The API uses range-based pagination. A `range=0-99` returns up to 100 results. The HTTP status code indicates whether more results exist:

| Status | Meaning |
|--------|---------|
| `200` | All results returned (no more pages) |
| `206` | Partial content (more results available — increment range) |

```mermaid
flowchart TD
    A[Start: range=0-99] --> B[Send API request]
    B --> C{HTTP Status?}
    C -->|200| D[All results received<br/>Move to next region/city]
    C -->|206| E[More results exist]
    E --> F[Increment: range=100-199]
    F --> B
    
    style D fill:#2a9d8f,color:#fff
    style E fill:#e9c46a,color:#000
```

---

## Hotel ID Resolution — Deep Dive

The core challenge is mapping hotel names from the lounge HTML page to hotel IDs from the API. These are two separate data sources maintained by different systems within Accor, leading to inconsistencies.

### The Normalization Function

```javascript
function norm(n) {
    return n.toLowerCase()
        .replace(/[öô]/g, 'o')     // Mövenpick → movenpick, Swissôtel → swissotel
        .replace(/[éè]/g, 'e')     // café → cafe
        .replace(/[àá]/g, 'a')     // à → a
        .replace(/[üû]/g, 'u')     // Zürich → zurich
        .replace(/[ïî]/g, 'i')     // naïve → naive
        .replace(/ç/g, 'c')        // façade → facade
        .replace(/[^\w\s]/g, '')   // Remove all non-alphanumeric (except spaces)
        .replace(/\s+/g, ' ')      // Collapse multiple spaces
        .trim();
}
```

This function transforms hotel names into a canonical form for comparison. It handles the most common accented characters found in Accor's global hotel portfolio.

### Matching Strategy

```mermaid
flowchart TD
    subgraph "Step 1: Build Lookup Map"
        API_RES[API results for city] --> NORM_API[Normalize each hotel name]
        NORM_API --> MAP["aMap = { norm(name): hotel_data }"]
    end
    
    subgraph "Step 2: Try Exact Match"
        HTML_NAME[Hotel name from HTML] --> NORM_HTML[Normalize hotel name]
        NORM_HTML --> EXACT{"aMap[norm(name)] exists?"}
    end
    
    subgraph "Step 3: Try Substring Match"
        EXACT -->|No| SUBSTR[For each key in aMap]
        SUBSTR --> CHECK{"key contains norm(name)<br/>OR<br/>norm(name) contains key?"}
        CHECK -->|Yes| FOUND[Match Found ✓]
        CHECK -->|No, try next| SUBSTR
        SUBSTR -->|All checked, none match| UNMATCHED[Unmatched ✗]
    end
    
    EXACT -->|Yes| FOUND
    
    style FOUND fill:#2a9d8f,color:#fff
    style UNMATCHED fill:#e63946,color:#fff
```

The matching proceeds in two phases. Phase one performs exact lookup in a hash map keyed by normalized hotel names. Phase two falls back to substring matching — checking if either normalized name contains the other. This catches cases where one source uses an abbreviated or extended version of the name.

### Known Mismatch Patterns

The following patterns consistently cause matching failures:

**Pattern 1 — Word Spacing:**
The lounge page sometimes concatenates city names while the API separates them.

```
Lounge:  "Pullman HaiPhong Grand Hotel"
API:     "Pullman Hai Phong Grand Hotel"
norm():  "pullman haiphong grand hotel" ≠ "pullman hai phong grand hotel"
```

**Pattern 2 — Word Order:**
Hotel name components appear in different order between sources.

```
Lounge:  "Novotel Hong Kong Century"  
API:     "Novotel Century Hong Kong"
norm():  "novotel hong kong century" ≠ "novotel century hong kong"
```

**Pattern 3 — Abbreviation Spacing:**
Abbreviations may or may not have spaces.

```
Lounge:  "Novotel Phnom Penh BKK1"
API:     "Novotel Phnom Penh BKK 1"
norm():  "novotel phnom penh bkk1" ≠ "novotel phnom penh bkk 1"
```

**Pattern 4 — Name Truncation:**
One source uses a longer or shorter version of the name.

```
Lounge:  "Fairmont La Marina Rabat Salé Hotel And Residences"
API:     "Fairmont La Marina Rabat-Salé"
```

### Potential Improvements

The `norm()` function could be enhanced to handle more mismatch patterns:

```mermaid
graph LR
    subgraph "Current Algorithm"
        A1[Lowercase] --> A2[Replace accents]
        A2 --> A3[Remove non-alphanum]
        A3 --> A4[Collapse spaces]
    end
    
    subgraph "Proposed Improvements"
        B1["Remove ALL spaces<br/>catches 'HaiPhong' vs 'Hai Phong'"]
        B2["Sort words alphabetically<br/>catches word order differences"]
        B3["Brand-prefix matching<br/>same brand + same city = likely match"]
        B4["Levenshtein distance<br/>catches minor typos"]
    end
    
    A4 -.->|future| B1
    A4 -.->|future| B2
    A4 -.->|future| B3
    A4 -.->|future| B4
    
    style A4 fill:#264653,color:#fff
    style B1 fill:#e9c46a,color:#000
    style B2 fill:#e9c46a,color:#000
    style B3 fill:#e9c46a,color:#000
    style B4 fill:#e9c46a,color:#000
```

---

## Backup Resolution: City-Search Bookmarklet

When the primary matching fails, a backup bookmarklet (Bookmarklet 4) automates the manual resolution process:

```mermaid
sequenceDiagram
    participant User
    participant BM4 as Bookmarklet 4
    participant Clip as Clipboard
    participant Accor as all.accor.com/booking

    User->>Clip: Copy extraction JSON (with null IDs)
    User->>BM4: Run bookmarklet
    BM4->>Clip: Read JSON from clipboard
    
    loop For each city with unmatched hotels
        BM4->>Accor: fetch('/booking/en/accor/hotels/{city}')
        Accor-->>BM4: HTML with hotel cards
        BM4->>BM4: Parse data-hotel-id from cards
        BM4->>BM4: Match by brand + word overlap
    end
    
    BM4->>Clip: Write updated JSON (with resolved IDs)
    BM4->>User: Display: "Resolved N hotel IDs"
```

The backup matching uses a more aggressive strategy: it extracts the brand name (first word of the hotel name, e.g., "Pullman", "Sofitel") and then checks if at least 50% of significant words (length > 3) from the unmatched hotel name appear in the API result name. This handles most of the mismatch patterns that defeat the primary matcher.

```javascript
// Backup matching logic (simplified)
ch.forEach(function(h) {
    var normH = h.name.toLowerCase().replace(/[^a-z0-9 ]/g, '').trim();
    var brand = (normH.split(' ')[0] || '').toLowerCase();
    
    cards.forEach(function(card) {
        var normName = cardName.toLowerCase().replace(/[^a-z0-9 ]/g, '').trim();
        
        // Must match brand
        if (!normName.includes(brand)) return;
        
        // Check word overlap (50% threshold)
        var words = normH.split(' ').filter(w => w.length > 3);
        var matchCount = words.filter(w => normName.includes(w)).length;
        if (matchCount >= Math.ceil(words.length * 0.5)) {
            // Match found — assign hotel ID
            hotel.id = card.getAttribute('data-hotel-id');
        }
    });
});
```

---

## API Usage Patterns

### Lounge Extraction (Bookmarklet 1)

The lounge extraction makes one synchronous API call per city that has lounge hotels. With ~200+ unique cities globally, this results in ~200 sequential requests over 3-4 minutes.

```mermaid
gantt
    title Bookmarklet 1 Execution Timeline
    dateFormat X
    axisFormat %s
    
    section Phase 1
    HTML Scraping           :a1, 0, 2
    
    section Phase 2
    API Key Capture         :a2, 2, 5
    
    section Phase 3
    City 1 API call         :a3, 5, 6
    City 2 API call         :a4, 6, 7
    City 3 API call         :a5, 7, 8
    ... ~200 cities         :a6, 8, 180
    Last city API call      :a7, 180, 181
    
    section Output
    Copy JSON to clipboard  :a8, 181, 182
```

Each API call uses synchronous XHR (`false` parameter in `xhr.open`), which blocks the browser's main thread. This is intentional — it simplifies the control flow and ensures sequential processing. The 30ms `setTimeout` between cities provides a brief yield to prevent the browser from becoming completely unresponsive.

### Breakfast Extraction (Bookmarklet 2)

The breakfast extraction makes paginated API calls across 7 regions. Each region may require multiple pages (100 hotels per page), totaling ~75-80 API calls for ~7,400 hotels.

```mermaid
graph TD
    subgraph "Region: Africa"
        AF1[Page 0-99] --> AF2[Page 100-199]
        AF2 --> AFN[... until status 200]
    end
    
    subgraph "Region: Asia"
        AS1[Page 0-99] --> AS2[Page 100-199]
        AS2 --> ASN[... ~30+ pages]
    end
    
    subgraph "Region: Europe"
        EU1[Page 0-99] --> EU2[Page 100-199]
        EU2 --> EUN[... ~20+ pages]
    end
    
    AFN --> AS1
    ASN --> EU1
    EUN --> MORE[... 4 more regions]
    MORE --> DONE[All ~7,400 hotels collected]
    
    style DONE fill:#2a9d8f,color:#fff
```

---

## Data Integrity Considerations

### Duplicate Hotel IDs

The `EXECUTIVE_LOUNGE_HOTEL_IDS` Set in `content.js` may contain source-level duplicates (same ID appearing multiple times in the array literal). The `Set` constructor handles this automatically — duplicates are silently ignored. This is by design: the source data from the extraction may include the same hotel under multiple names or slightly different entries.

Examples of intentional duplicates in the source:

```javascript
'A0C5', // Pullman Kuala Lumpur City Centre - Hotel & Residences
'A0C5', // Pullman Kuala Lumpur City Centre Hotel & Residences
// Same hotel, slightly different name format

'B4U9', // Mövenpick BDMS Wellness Resort Bangkok
'B4U9', // Mövenpick BDMS Wellness Resort Bangkok
// Exact duplicate (same name)

'B8D7', // Pullman Dubai Downtown
'B8D7', // Pullman Dubai Downtown
// Exact duplicate
```

### Unmatched Hotels

Approximately 58 hotels in the current dataset have `null` hotel IDs (listed under the `UNMATCHED HOTELS` comment section). These represent hotels that could not be automatically matched via either the primary or backup resolution methods. They are tracked as a TODO for manual resolution.

### Data Freshness

The extension's hotel data is only as current as the last monthly update. Hotels added to or removed from Accor's lounge program between updates will not be reflected in the extension until the next extraction cycle.

---

## Architecture Decision Records

### ADR-1: Why Hardcoded IDs Instead of Runtime API Calls?

**Decision:** Hotel IDs are hardcoded in `content.js` rather than fetched at runtime.

**Context:** The extension could theoretically call the Accor API at runtime to check each hotel's lounge status.

**Rationale:** There is no API endpoint or label for Executive Lounges. The only source is the HTML page, which requires browser context to scrape. Making runtime API calls would also add latency, require API key management, and create a dependency on API availability. Hardcoding ensures the extension works instantly, offline, and reliably.

**Trade-off:** Monthly manual updates are required to keep the data current.

### ADR-2: Why MutationObserver + Polling Instead of One Approach?

**Decision:** Use both MutationObserver (for dynamic cards) and URL polling (for route changes).

**Context:** Accor's SPA updates the DOM dynamically and changes URLs via `pushState`.

**Rationale:** MutationObserver catches DOM changes but not URL changes. URL polling catches route changes but not DOM mutations. Together they provide complete coverage of all scenarios where new hotel cards appear.

### ADR-3: Why Bookmarklets Instead of a Node.js Script?

**Decision:** Data extraction uses browser bookmarklets rather than server-side scripts.

**Context:** The extraction requires browser context (DOM access for HTML scraping) and the API key (embedded in the page's JavaScript).

**Rationale:** Bookmarklets run directly in the browser with full access to the page DOM and JavaScript context. A Node.js script would require Puppeteer/Playwright to render the page, which adds complexity. The bookmarklet approach is zero-dependency and portable — any browser can run it.

**Trade-off:** The extraction is manual and requires a human to click the bookmarklet each month.

---

> 📖 **Previous:** [[Data Pipeline & Monthly Update Workflow]]  
> 📖 **Back to:** [[Home]]