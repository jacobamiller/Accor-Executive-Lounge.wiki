# Architecture Overview

This page provides a detailed architectural breakdown of the Accor Executive Lounge Highlighter Chrome extension, covering every component, its responsibilities, and how they interact.

---

## System Context Diagram

The extension operates at the intersection of three systems: the Chrome browser, the Accor booking website, and a manual data pipeline that feeds hotel IDs into the source code.

```mermaid
graph LR
    subgraph "User's Browser"
        U[User] -->|searches hotels| AB[all.accor.com/booking]
        CE[Chrome Extension<br/>content.js] -->|reads data-hotel-id| AB
        CE -->|injects styles + badges| AB
    end
    
    subgraph "Data Source (Monthly)"
        LP[Accor Lounge Page<br/>HTML Table ~309 hotels] -->|bookmarklet scrapes| EX[Extraction Script]
        EX -->|fuzzy-matches names| CAPI[Accor Catalog API]
        CAPI -->|returns hotel IDs| EX
        EX -->|JSON snapshot| REPO[GitHub Repo<br/>data/lounge/]
        REPO -->|developer copies IDs| CE
    end
    
    style CE fill:#e63946,color:#fff
    style AB fill:#457b9d,color:#fff
    style LP fill:#2a9d8f,color:#fff
```

## Component Architecture

The extension consists of only two files with distinct responsibilities:

```mermaid
graph TD
    subgraph "manifest.json"
        MV[manifest_version: 3]
        NAME[name: Accor Executive Lounge Highlighter]
        VER[version: 2.0]
        CS_CFG[content_scripts config]
        MATCH[matches: all.accor.com/booking/*]
        RUNAT[run_at: document_idle]
    end
    
    subgraph "content.js"
        DATA[EXECUTIVE_LOUNGE_HOTEL_IDS<br/>Set of ~309 hotel IDs]
        INJ[injectStyles]
        HC[highlightCard]
        HCS[highlightCards]
        OBS[MutationObserver<br/>startObserver / stopObserver]
        INIT[init]
        ROUTE[watchRouteChanges<br/>URL polling IIFE]
    end
    
    CS_CFG --> MATCH
    CS_CFG --> RUNAT
    RUNAT -->|triggers| INIT
    INIT --> INJ
    INIT --> HCS
    INIT --> OBS
    HCS -->|for each card| HC
    HC -->|checks membership| DATA
    ROUTE -->|on URL change| INIT
    
    style DATA fill:#e63946,color:#fff
    style OBS fill:#264653,color:#fff
    style ROUTE fill:#264653,color:#fff
```

---

## manifest.json — Extension Configuration

The manifest is minimal by design. There is no background service worker, no popup UI, no permissions beyond the implicit content script injection.

```json
{
  "manifest_version": 3,
  "name": "Accor Executive Lounge Highlighter",
  "version": "2.0",
  "description": "Highlights Accor hotels globally that have an Executive Lounge with a red border and badge on search results.",
  "content_scripts": [
    {
      "matches": ["https://all.accor.com/booking/*"],
      "js": ["content.js"],
      "run_at": "document_idle"
    }
  ]
}
```

### Key Design Decisions

**Manifest V3 only** — The extension uses Chrome's latest manifest format. No `manifest_version: 2` fallback is provided.

**Single content script** — All logic lives in `content.js`. There is no background script, popup, or options page, keeping the extension lightweight and focused.

**`document_idle` injection** — The script runs after the DOM is ready but before all subresources finish loading. This is ideal because Accor's booking page renders hotel cards via JavaScript after initial page load — the MutationObserver catches these.

**Broad URL match** — The pattern `https://all.accor.com/booking/*` matches any booking page globally (e.g., `/booking/en/accor/hotels/dubai`, `/booking/fr/accor/hotels/paris`). Version 1.0 was limited to Vietnam; version 2.0 expanded to global coverage.

**No special permissions** — The extension requires zero additional Chrome permissions. Content scripts injected via `matches` only need host access to the matched URL pattern, which is declared implicitly.

---

## content.js — Runtime Architecture

### Execution Flow

```mermaid
sequenceDiagram
    participant Chrome
    participant CS as content.js
    participant DOM as Accor DOM
    participant MO as MutationObserver
    participant RP as Route Poller

    Chrome->>CS: Inject at document_idle
    CS->>CS: init()
    CS->>DOM: injectStyles() — add CSS rules
    CS->>DOM: highlightCards() — scan existing cards
    CS->>MO: startObserver() — watch for new cards
    
    Note over RP: IIFE starts independently
    RP->>RP: setInterval(1000ms)
    
    loop Every 1 second
        RP->>RP: Check location.href changed?
        alt URL changed to /booking/* path
            RP->>MO: stopObserver()
            RP->>CS: init() — reinitialize
        end
    end
    
    loop On DOM mutations
        MO->>MO: Check addedNodes
        alt Node is hotel card with data-hotel-id
            MO->>CS: highlightCard(node)
        end
        alt Node contains hotel cards
            MO->>CS: querySelectorAll → highlightCard()
        end
    end
```

### The Hotel ID Data Store

The core data structure is a JavaScript `Set` containing alphanumeric hotel IDs (typically 4 characters). The `Set` provides O(1) lookup time, which is critical since the observer may process many cards rapidly during infinite scroll.

```javascript
const EXECUTIVE_LOUNGE_HOTEL_IDS = new Set([
    // ===== AFRICA =====
    'B4P0', // Mövenpick Ambassador Hotel Accra
    // ===== ASIA =====
    'A593', // Fairmont Baku Flame Towers
    '6526', // Sofitel Phnom Penh Phokeethra
    // ... ~309 entries organized by continent > country
]);
```

IDs are organized with inline comments showing continent sections, country subsections, and the hotel name for each ID. This makes manual auditing possible — a developer can scan the list and verify entries against the Accor website.

### Style Injection

The `injectStyles()` function creates a `<style>` element with two CSS classes:

```javascript
function injectStyles() {
    if (document.getElementById('exec-lounge-styles')) return; // idempotent guard
    const style = document.createElement('style');
    style.id = 'exec-lounge-styles';
    style.textContent = `
        .exec-lounge-highlighted {
            border: 4px solid #e63946 !important;
            border-radius: 6px !important;
            position: relative !important;
        }
        .exec-lounge-badge {
            position: absolute;
            top: 8px;
            right: 8px;
            background: #e63946;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            padding: 3px 8px;
            border-radius: 4px;
            z-index: 10;
            pointer-events: none;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            white-space: nowrap;
            box-shadow: 0 1px 3px rgba(0,0,0,0.3);
        }
    `;
    document.head.appendChild(style);
}
```

The idempotent guard (`getElementById` check) prevents duplicate style injection if `init()` is called multiple times due to route changes.

The `!important` declarations override Accor's own styles. The badge uses `pointer-events: none` so it doesn't interfere with click events on the card.

### Card Highlighting Logic

```mermaid
flowchart TD
    A[highlightCard called with card element] --> B{card has data-hotel-id?}
    B -->|Yes| C{ID in EXECUTIVE_LOUNGE_HOTEL_IDS Set?}
    B -->|No| Z[Return — not a hotel card]
    C -->|No| Z
    C -->|Yes| D{Already highlighted?<br/>data-exec-lounge-highlighted = true?}
    D -->|Yes| Z
    D -->|No| E[Set data-exec-lounge-highlighted = true]
    E --> F[Add CSS class: exec-lounge-highlighted]
    F --> G[Create badge div: Executive Lounge ✓]
    G --> H[Append badge to card]
    
    style E fill:#2a9d8f,color:#fff
    style F fill:#e63946,color:#fff
    style G fill:#e63946,color:#fff
```

The function performs three guard checks before modifying the DOM: the element must have a `data-hotel-id` attribute, that ID must exist in the Set, and the card must not already be highlighted. This triple-guard pattern makes the function safe to call repeatedly on the same elements.

```javascript
function highlightCard(card) {
    const hotelId = card.getAttribute('data-hotel-id');
    if (!EXECUTIVE_LOUNGE_HOTEL_IDS.has(hotelId)) return;
    if (card.getAttribute('data-exec-lounge-highlighted') === 'true') return;
    
    card.setAttribute('data-exec-lounge-highlighted', 'true');
    card.classList.add('exec-lounge-highlighted');
    
    const badge = document.createElement('div');
    badge.className = 'exec-lounge-badge';
    badge.textContent = 'Executive Lounge ✓';
    card.appendChild(badge);
}
```

### MutationObserver — Dynamic Content Detection

Accor's booking platform is a JavaScript-heavy SPA that loads hotel cards dynamically (infinite scroll, filter changes, etc.). The `MutationObserver` ensures newly added cards are highlighted without polling.

```javascript
function startObserver() {
    if (observer) return; // prevent duplicate observers
    observer = new MutationObserver((mutations) => {
        for (const mutation of mutations) {
            for (const node of mutation.addedNodes) {
                if (node.nodeType !== Node.ELEMENT_NODE) continue;
                // Direct match: the added node IS a hotel card
                if (node.classList?.contains('result-list-item') 
                    && node.hasAttribute('data-hotel-id')) {
                    highlightCard(node);
                }
                // Descendant match: the added node CONTAINS hotel cards
                if (node.querySelectorAll) {
                    node.querySelectorAll('div.result-list-item[data-hotel-id]')
                        .forEach(highlightCard);
                }
            }
        }
    });
    observer.observe(document.body, { subtree: true, childList: true });
}
```

The observer watches `document.body` with `subtree: true` and `childList: true`. This is a broad configuration that catches insertions anywhere in the DOM tree. Each mutation is scanned for both direct hotel card nodes and container nodes that may hold hotel cards as descendants.

### SPA Route Change Detection

Accor's booking pages use client-side routing — the URL changes without a full page reload. Since Chrome's content script injection only fires on actual navigation events, the extension polls for URL changes:

```javascript
(function watchRouteChanges() {
    let lastUrl = location.href;
    setInterval(() => {
        if (location.href === lastUrl) return;
        lastUrl = location.href;
        const isTarget = /all\.accor\.com\/booking/i.test(location.href);
        stopObserver();
        if (isTarget) init();
    }, 1000);
})();
```

This IIFE runs independently of `init()`. Every second, it checks if `location.href` has changed. When a change is detected, it stops the current observer (to avoid stale references) and reinitializes if the new URL still matches the booking pattern. The 1-second interval is a deliberate trade-off between responsiveness and CPU overhead.

---

## Lifecycle Summary

```mermaid
stateDiagram-v2
    [*] --> Injected: Chrome matches URL pattern
    Injected --> Initialized: init() called
    Initialized --> Monitoring: Observer + Route Poller active
    
    Monitoring --> URLChanged: Route poller detects new URL
    URLChanged --> ObserverStopped: stopObserver()
    ObserverStopped --> Initialized: URL matches /booking/* → init()
    ObserverStopped --> Idle: URL doesn't match /booking/*
    
    Monitoring --> CardAdded: MutationObserver fires
    CardAdded --> CardChecked: highlightCard() called
    CardChecked --> Monitoring: Continue observing
    
    Idle --> URLChanged: Route poller detects new URL
```

---

> 📖 **Next:** [[Content Script Deep Dive]] for detailed analysis of each function and CSS strategy
> 
> 📖 **See also:** [[Data Pipeline & Monthly Update Workflow]] for how hotel IDs are sourced and maintained