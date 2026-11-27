[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Latviešu**

# Oficiāla tiesību aktu un judikatūras meklēšana jūsu AI asistentam — Latvija (`lv-legal-mcp`)

Šis bezmaksas Model Context Protocol (MCP) serveris tikai lasīšanas režīmā savieno jūsu AI lietotni (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) tieši ar `likumi.lv` un Latvijas Tiesu portālu (`eli.tiesas.lv`) valstij **Latvija**.

**Bezmaksas & Atvērtā koda (MIT) · Tikai lasīšana oficiālajos portālos · Bez API atslēgām · Nepiekļūst privātajiem failiem · Noņemšana ar 1 klikšķi**

---

## Vienkārša instalēšana (Bez programmēšanas, bez ZIP)

> [!TIP]
> **1 faila instalētājs (Bez ZIP atarhivēšanas):** Lejupielādējiet tikai vienu failu zemāk un veiciet dubultklikšķi — tas fonā automātiski lejupielādē visus nepieciešamos failus no GitHub un atver iestatīšanas logu. Pilns ZIP (`<> Code` → `Download ZIP`) ir pieejams arī pēc izvēles.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/lv-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/lv-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Vajadzīgas vairākas valstis? Izmantojiet **[Vienoto vairāku valstu instalētāju (jurisatlas/cli)](https://github.com/jurisatlas/cli)** vai **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Lejupielādēt 1 failu:** Noklikšķiniet uz Windows (`.bat`) vai macOS (`.command`) saites augstāk (vai izvēles pilnā ZIP).
2. **Dubultklikšķis palaišanai:** Palaišanas fails fonā automātiski lejupielādē aktuālos failus no GitHub un atver vedni.
3. **Pievienot AI lietotnes:** Pārskatiet automātiski atrastās AI programmas (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), noklikšķiniet uz **Install to Selected AI Clients** un restartējiet AI lietotni.

**Piezīme par ChatGPT Desktop / Web un Claude Web:** Šīs lietotnes izmanto attālinātu HTTPS MCP URL (`--transport streamable-http`, skatīt zemāk).

### Savienojums ar MCP saiti vai JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `lv-legal-mcp` via `https://github.com/jurisatlas/lv-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `lv-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Redzat Windows SmartScreen vai macOS Gatekeeper brīdinājumu? (Normāli & Droši)</b></summary>

- **Windows (SmartScreen):** Noklikšķiniet uz **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Atveriet **System Settings → Privacy & Security** un noklikšķiniet uz **Open Anyway**.

</details>

**Drošība & Noņemšana ar 1 klikšķi:** Darbojas tikai lasīšanas režīmā ar publiskiem oficiālajiem reģistriem un nepiekļūst personīgajiem failiem. Lai noņemtu, atveriet instalētāju atkārtoti un noklikšķiniet uz **Uninstall / Remove**.

---

## Izmēģiniet tūlīt: 3 parauga pieprasījumi

1. > Pārbaudi atsauci `ECLI:LV:AT:2024:0101.SKC000124 or Likumi.lv` oficiālajos reģistros (Latvija) un apkopo galveno tiesību normu vai secinājumu.
2. > Sameklē spēkā esošos tiesību aktus un judikatūru valstī Latvija par konkrētu juridisku jautājumu ar oficiālajām saitēm.
3. > Parādi tiesu instanču sistēmu valstī Latvija un atrodi nesenus apgabaltiesu nolēmumus.

---

## Tiesu instances un oficiālie avoti

| Tiesu instance | Aptvertās tiesas |
|:---|:---|
| **1. instance (Rajona tiesas un Administratīvā rajona tiesa)** | 9 Rajona (pilsētas) tiesas (District/City Courts) & Administratīvā rajona tiesa |
| **2. instance (5 Apgabaltiesas)** | 5 Apgabaltiesas (Rīgas, Kurzemes, Latgales, Vidzemes, Zemgales Regional Courts) & Administratīvā apgabaltiesa |
| **3. instance (Augstākā tiesa / Senāts un Satversmes tiesa)** | Augstākā tiesa / Senāts (Supreme Court of Latvia) & Satversmes tiesa (Constitutional Court) |

- **Likumi.lv Official Legislation Portal (Latvijas Vēstnesis):** [https://likumi.lv](https://likumi.lv) (`likumi.lv`, `vestnesis.lv`, `saeima.lv`)
- **Latvijas Tiesu Portāls (eli.tiesas.lv — Anonymized Judgments of District, Regional & Supreme Courts):** [https://eli.tiesas.lv](https://eli.tiesas.lv) (`tiesas.lv`, `eli.tiesas.lv`, `at.gov.lv`, `satv.tiesa.gov.lv`)

---

<details>
<summary><b>Tehniskā uzziņa izstrādātājiem (6 MCP rīki, 3 uzvednes, uvx, manuāls JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Latvia. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Latvia, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Regional Courts (Apgabaltiesas), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Latvia. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Latvia citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/lv-legal-mcp/archive/refs/heads/main.zip lv-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/lv-legal-mcp/archive/refs/heads/main.zip lv-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "lv-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/lv-legal-mcp/archive/refs/heads/main.zip",
        "lv-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "lv-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/lv-legal-mcp/archive/refs/heads/main.zip",
        "lv-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Nav juridiska konsultācija:** JurisAtlas ir izpētes palīgrīks. Vienmēr pārbaudiet tekstus oficiālajos avotos. Tikai `VERIFIED_OFFICIAL_RECORD` nāk no oficiāla API. ([MIT License](../LICENSE))
