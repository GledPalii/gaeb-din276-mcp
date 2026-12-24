# GAEB XML & DIN 276:2018-12 — German Construction Tender MCP Server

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

Get your free API token on [Apify](https://apify.com/bau-mcp/gaeb-din276-mcp-server) (Free tier includes $5/month of platform credit — up to 250 GAEB parses free).

### Claude Desktop / Cursor / Windsurf (`mcpServers` JSON)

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

## Keywords (DE / EN)
GAEB DA XML 3.2, GAEB DA XML 3.3, GAEB 90, X81, X82, X83, X84, X86, D83, D84, Leistungsverzeichnis, Ausschreibung, Preisspiegel, Mischkalkulation, VOB/A, DIN 276:2018-12, Kostengruppen KG 100-800, HOAI anrechenbare Kosten, ORCA AVA, RIB iTWO, California.pro, German ConTech MCP Server.
