# GAEB XML & DIN 276:2018-12 — German Construction Tender MCP Server


[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GAEB%20XML%20%26%20DIN%20276&connectorUrl=https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dbau-mcp%2Fgaeb-din276-mcp-server)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gledpalii-gaeb-din276-mcp-53516a02/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gledpalii-gaeb-din276-mcp-53516a02)


**The first deterministic Model Context Protocol (MCP) server built specifically for German AVA construction tendering (*Ausschreibung, Vergabe, Abrechnung*).**

Live Hosted Remote MCP Server on Apify Store: **[apify.com/bau-mcp/gaeb-din276-mcp-server](https://apify.com/bau-mcp/gaeb-din276-mcp-server)**

Give Claude, ChatGPT, Cursor, Windsurf, LangChain, CrewAI, or custom ConTech AI agents **zero-hallucination, mathematically exact** tools to parse **GAEB DA XML (3.1 / 3.2 / 3.3 — X81–X89)** and legacy **GAEB 90 (D81–D86)** Bills of Quantities (*Leistungsverzeichnisse*), run **VOB/A compliance audits**, compare multiple contractor bids in a **Preisspiegel** with automatic *Mischkalkulation* detection, generate valid **GAEB X84** bid XML files, and classify/validate construction costs against **DIN 276:2018-12 (KG 100–800)**.

---

## Included MCP Tools (Pay-Per-Event on Apify)

| MCP Tool | Event Name | Price (USD) | Capabilities |
|---|---|---:|---|
| `parse_gaeb_boq` | `gaeb-parse` | $0.02 | Parse GAEB DA XML (3.1–3.3, X81–X89) & legacy GAEB 90 (D81–D86) with exact `Decimal` (`ROUND_HALF_UP`) math verification & pagination. |
| `audit_gaeb_compliance` | `gaeb-audit` | $0.03 | 12-point German AVA & VOB/A pre-submission QA audit (XML IDs, OZs, missing mandatory prices, `0.01 EUR` Mischkalkulation, line/category/grand totals). |
| `compare_gaeb_bids` | `gaeb-compare` | $0.05 | Multi-bidder **Preisspiegel**: ranks 2+ contractor X84/D84 bids by OZ & trade, compares against optional X82/X83 baseline, detects `PENNY_PRICE`, `SPECULATIVE_LOW`, `SPECULATIVE_HIGH`, `QTY_TAMPERED`, and `MISSING_PRICE`. |
| `generate_gaeb_x84_bid` | `gaeb-generate-x84` | $0.05 | Deterministically converts an X83 tender + unit prices into a valid **GAEB DA XML X84** bid preserving every XML ID/OZ/text node, computing Net/VAT/Gross totals, and running an automatic self-audit. |
| `classify_and_validate_din276` | `din276-validate` | $0.03 | Validates `<CtlgAssign>` tags, flags DIN 276-1:2008-12 -> 2018-12 legacy traps (KG 760->800, 370->380, 770->760), classifies unassigned items across KG 100–800, and calculates **HOAI anrechenbare Kosten** (KG 300 + KG 400). |
| `lookup_din276_code` | `din276-lookup` | $0.005 | Authoritative lookup of official DIN 276:2018-12 cost groups (KG 100–800) by code or German/English keyword. |
| `export_preisspiegel_csv` | `gaeb-export` | $0.02 | Exports single BoQs or full multi-bidder Preisspiegel into Excel-ready German CSV (UTF-8 BOM, `;` delimiter, German decimal comma). |

### Built-in MCP Resources & Prompts (Free)
- **Resources:** `din276://catalog/2018-12`, `gaeb://phases/reference`
- **Prompts:** `german_preisspiegel_award_memo`, `bidder_x84_sanity_check`

---

## Quick Connect (Streamable HTTP Remote MCP)

### 1-Click OAuth 2.1 Connect (Recommended — No API Token Needed)

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GAEB%20XML%20%26%20DIN%20276&connectorUrl=https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dbau-mcp%2Fgaeb-din276-mcp-server)

**Remote MCP Endpoint (OAuth 2.1):**
```
https://mcp.apify.com/?tools=bau-mcp/gaeb-din276-mcp-server
```

```json
{
  "mcpServers": {
    "gaeb-din276": {
      "url": "https://mcp.apify.com/?tools=bau-mcp/gaeb-din276-mcp-server"
    }
  }
}
```

### Bearer Token Alternative (Claude Desktop / Cursor / Windsurf)

Get your free API token on [Apify](https://apify.com/bau-mcp/gaeb-din276-mcp-server) (Free tier includes $5/month of platform credit — up to 250 GAEB parses free).

```json
{
  "mcpServers": {
    "gaeb-din276": {
      "url": "https://bau-mcp--gaeb-din276-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Python (`fastmcp` Client)

```python
import asyncio
from fastmcp import Client
from fastmcp.client.transports import StreamableHttpTransport

async def main():
    transport = StreamableHttpTransport(
        url="https://bau-mcp--gaeb-din276-mcp-server.apify.actor/mcp",
        headers={"Authorization": "Bearer <YOUR_APIFY_TOKEN>"},
    )
    async with Client(transport) as client:
        res = await client.call_tool("lookup_din276_code", {"query": "Wärmepumpe"})
        print(res.content[0].text)

asyncio.run(main())
```

---

## Example Output: Multi-Bidder Preisspiegel (`compare_gaeb_bids`)

| Rang | Bieter | Netto (EUR) | Diff. vs. Mindestbietender | Fehlpos. | Anomalien | Mathe |
|---:|---|---:|---:|---:|---:|:---:|
| 1 | **Schmidt Tief- und Hochbau AG** | 178,501.80 | 0.00 (0.0%) | 1 | 4 | FEHLER |
| 2 | **Müller Bau GmbH** | 186,090.00 | +7,588.20 (+4.3%) | 0 | 0 | OK |
| 3 | **Weber Premium Bau GmbH** | 202,700.00 | +24,198.20 (+13.6%) | 0 | 1 | OK |

---

## Deutsch: AVA- & GAEB-MCP-Server für das deutsche Bauwesen

Dieser deterministische Remote-MCP-Server verbindet KI-Assistenten (Claude, ChatGPT, Cursor, Windsurf) direkt mit prüfsicheren Werkzeugen für die **Ausschreibung, Vergabe und Abrechnung (AVA)**:

- **GAEB-LV-Parser (`parse_gaeb_boq`):** Exakte Auswertung von **GAEB DA XML (3.1 / 3.2 / 3.3 — X81–X89)** sowie **GAEB 90 (D81–D86)** mit `Decimal`-Genauigkeit (`ROUND_HALF_UP`).
- **VOB/A- & Qualitätsprüfung (`audit_gaeb_compliance`):** 12-Punkte-Prüfung auf fehlende Pflichtpreise, `0,01 EUR`-Mischkalkulation, XML-IDs, OZ-Struktur und Summenkontrolle.
- **Preisspiegel & Angebotsvergleich (`compare_gaeb_bids`):** Automatischer Bietervergleich (X84/D84 gegen X82/X83) inkl. Erkennung von Spekulationspreisen und Mengenänderungen sowie Excel-CSV-Export (`export_preisspiegel_csv`).
- **GAEB-X84-Angebotserstellung (`generate_gaeb_x84_bid`):** Erzeugt valide X84-Angebotsdateien aus X83-Ausschreibungen inkl. Netto-, MwSt.- und Bruttosummen.
- **DIN 276:2018-12 & HOAI (`classify_and_validate_din276`, `lookup_din276_code`):** Zuordnung der Kostengruppen KG 100–800, Erkennung veralteter DIN-276-2008-Zuordnungen und Berechnung der anrechenbaren Kosten nach HOAI (KG 300 + KG 400).

**Direktverbindung via OAuth 2.1:** `https://mcp.apify.com/?tools=bau-mcp/gaeb-din276-mcp-server`

---

## Keywords (DE / EN)
GAEB DA XML 3.2, GAEB DA XML 3.3, GAEB 90, X81, X82, X83, X84, X86, D83, D84, Leistungsverzeichnis, Ausschreibung, Preisspiegel, Mischkalkulation, VOB/A, DIN 276:2018-12, Kostengruppen KG 100-800, HOAI anrechenbare Kosten, ORCA AVA, RIB iTWO, California.pro, German ConTech MCP Server.

## More AI-First Commercial MCP Servers by BAU MCP

- **App Store & Google Play Reviews & Intelligence MCP:** [apify.com/bau-mcp/app-store-google-play-mcp](https://apify.com/bau-mcp/app-store-google-play-mcp) — Unified iOS & Android reviews, 8-category 1–3★ pain points, version regression alerts, and competitor matrices.
- **US Mortgage MISMO 3.4 XML & CFPB TRID Compliance MCP:** [apify.com/bau-mcp/mismo-trid-mortgage-mcp](https://apify.com/bau-mcp/mismo-trid-mortgage-mcp) — Deterministic ULAD DU/LPA audits, PITI/DTI/LTV math, CFPB TRID LE vs CD tolerance cures, and 2026 QM checks.

## Registry & Directory Links

- Glama MCP Connector: https://glama.ai/mcp/connectors/io.github.GledPalii/gaeb-din276-mcp

[![M8ven Score](https://m8ven.ai/badge/mcp/gledpalii-gaeb-din276-mcp-6397fm?v=47493dbc75e1a30f3fbc5ab00e594ce3)](https://m8ven.ai/mcp/gledpalii-gaeb-din276-mcp-6397fm?s=readme)
