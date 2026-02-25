# Accor Executive Lounge Highlighter — Architecture Documentation

Welcome to the architecture wiki for the **Accor Executive Lounge Highlighter**, a Chrome extension (Manifest V3) that visually highlights hotels with Executive Lounges on Accor's booking platform.

## Table of Contents

- [[Architecture Overview]]
- [[Content Script Deep Dive]]
- [[Data Pipeline & Monthly Update Workflow]]
- [[API Integration & Hotel ID Resolution]]

---

## Quick Summary

| Aspect | Details |
|--------|---------|
| **Type** | Chrome Extension (Manifest V3) |
| **Language** | JavaScript (100%) |
| **Target Site** | `all.accor.com/booking/*` |
| **Core Function** | Highlight hotel cards that have an Executive Lounge |
| **Hotel Coverage** | ~309 hotels across all continents |
| **Data Source** | Accor's official lounge page + Catalog API enrichment |
| **Update Cadence** | Monthly (1st of each month) |

## High-Level Architecture

```mermaid
graph TB
    subgraph "Chrome Extension"
        M[manifest.json<br/>Manifest V3 Config] -->|injects| CS[content.js<br/>Content Script]
    end
    
    subgraph "Accor Booking Page"
        DOM[Hotel Search Results<br/>div.result-list-item] 
        CS -->|queries| DOM
        CS -->|observes mutations| DOM
        CS -->|adds border + badge| DOM
    end
    
    subgraph "Data Pipeline (Monthly)"
        SRC[Accor Lounge Page<br/>HTML Table] -->|Bookmarklet extracts| JSON[data/lounge/YYYY-MM.json<br/>Enriched Hotel Data]
        API[Accor Catalog API<br/>api.accor.com] -->|enriches with IDs| JSON
        JSON -->|IDs copied to| CS
    end
    
    style CS fill:#e63946,color:#fff
    style DOM fill:#457b9d,color:#fff
    style JSON fill:#2a9d8f,color:#fff
```

## Repository Structure

```
Accor-Executive-Lounge/
├── manifest.json              # Chrome extension manifest (v3)
├── content.js                 # Content script — core extension logic
├── MONTHLY_UPDATE_GUIDE.md    # Operational guide with bookmarklet code
└── data/
    └── lounge/
        └── 2026-02.json       # Monthly lounge hotel snapshots
```

## How It Works (30-Second Version)

1. User searches for hotels on `all.accor.com/booking/*`
2. Chrome injects `content.js` at `document_idle`
3. The script holds a hardcoded `Set` of ~309 hotel IDs known to have Executive Lounges
4. It scans all `div.result-list-item[data-hotel-id]` elements on the page
5. Any card whose `data-hotel-id` is in the Set gets a **red border** and an **"Executive Lounge ✓"** badge
6. A `MutationObserver` watches for dynamically loaded cards (infinite scroll, filters)
7. A URL-polling loop detects SPA route changes and reinitializes on new searches

---

> 📖 **Continue reading:** [[Architecture Overview]] for the full component breakdown with diagrams.