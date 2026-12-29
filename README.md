# DocketGrade MCP (`com.docketgrade/mcp`)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-docketgrade-docketgrade-mcp-plugin-24e02319/badge.svg)](https://www.tensorblock.co/mcp/servers/github-docketgrade-docketgrade-mcp-plugin-24e02319)

**Deterministic U.S. FDA Regulatory & NIH PMC Human Clinical Trial Provenance Server for Dietary Supplements, Functional Foods, and Cosmetics (MoCRA).**

Published by **[Verbatim Logic](https://verbatimlogic.com)** for **[DocketGrade](https://docketgrade.com/mcp)**.

- **Remote Endpoint (Streamable HTTP, MCP `2025-06-18`):** `https://docketgrade.com/api/mcp`
- **Official Registry Name:** `com.docketgrade/mcp` (`v0.2.0`)
- **Authentication:** `$0` Free Showcase Sandbox requires **no sign-in and no API key** (`Authorization` header optional; Team PRO full-corpus access uses `Authorization: Bearer dgmcp_<workspace_key>`)
- **Runtime Integrity:** `0%` Generative AI in runtime · immutable SHA-256 `EvidenceAnchors` · `0%` PHI / Zero-PII · `npx mcp-tdqs@0.2.0 lint` `0 errors / 0 warnings / 0 notes`

---

## Why DocketGrade MCP (CPG Supplement, Food & Cosmetics vs. Pharma GxP)

Most public FDA MCP servers focus on Rx drug approvals (Orange Book / Purple Book) or medical devices (510(k) / PMA). **DocketGrade MCP** is built specifically for U.S. consumer-packaged-goods (CPG) compliance, QA/RA, formulation, and legal review teams operating under:

- **Dietary Supplements (DSHEA / 21 CFR Part 111 / 21 CFR 101.93)**
- **Functional Foods (FSVP / Title 21 CFR labeling & cGMP)**
- **Cosmetics & Personal Care (MoCRA / Title 21 CFR Parts 201, 207, 211, 700–740)**

Every tool call queries a pre-built, deterministic, read-only evidence graph linking:

1. **U.S. FDA Warning Letters & Closeout Statuses** (`MARCS-CMS` IDs, verbatim challenged claims, cGMP observations, and resolved `dba` / `fka` / corporate rename chains for contract manufacturers and CDMOs).
2. **Binding Title 21 CFR Regulatory Text** (`up_to_date_as_of: 2026-12-10`) with automatic subsection canonicalization and cross-linked Warning Letter citation frequency.
3. **NIH PubMed Central Open Access Human Clinical Trials** (`CC BY` / `CC0` only, `0` retracted studies, `0` image binaries) with full **TASL + ORCID** attribution, parsed **2D JATS outcome tables** (`+/- 2` surrounding table rows), and **3-part funding / 4-state material supply** (including in-kind gift samples extracted from `[Acknowledgments]`) **and author COI disclosures**.

---

## Quick Connect (4 Supported Clients)

### 1. Claude.ai Web & Desktop (`$0` Free Sandbox · No sign-in)

**1-Click Pre-Fill (fastest):**

- [Add DocketGrade MCP to Claude.ai](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DocketGrade%20MCP&connectorUrl=https%3A%2F%2Fdocketgrade.com%2Fapi%2Fmcp)

**Manual setup:**

1. Open **Plugins** / **Customize -> Connectors -> Add custom connector**.
2. Set **Name** to `DocketGrade MCP` and **Remote MCP server URL** to `https://docketgrade.com/api/mcp`.
3. Keep the default **No sign-in (Detected)** setting and click **Add**.
4. *(Optional)* Switch the 7 read-only `docketgrade_*` tools to **Always allow** for uninterrupted multi-step audits.

> **Zero-BOM-Leak Tip (`0` Web-Fetch):** When auditing a confidential multi-ingredient Bill of Materials (BOM) or CDMO vendor list inside Claude, disable **Web Search** so proprietary formulations are never broadcast to third-party search engines. All DocketGrade MCP calls run directly against `https://docketgrade.com/api/mcp` with zero prompt logging and zero PII storage.

**Team PRO (`$1,990/yr`, up to 5 seats) & Claude Team / Enterprise:**

- In Claude Team / Enterprise, an **Organization Owner** adds the custom connector once for the workspace using the Bearer header `Authorization: Bearer dgmcp_<workspace_key>` (or individual Team PRO seat tokens issued from `https://docketgrade.com/account`).

---

### 2. Claude Code CLI

Add the `$0` keyless remote connector in one command:

```bash
claude mcp add --transport http docketgrade https://docketgrade.com/api/mcp
```

Or drop `.mcp.json` into your project root (`$0` Free Sandbox):

```json
{
  "mcpServers": {
    "docketgrade": {
      "type": "http",
      "url": "https://docketgrade.com/api/mcp"
    }
  }
}
```

**Team PRO full-corpus variant (`.mcp.json`):**

```json
{
  "mcpServers": {
    "docketgrade": {
      "type": "http",
      "url": "https://docketgrade.com/api/mcp",
      "headers": {
        "Authorization": "Bearer dgmcp_<workspace_key>"
      }
    }
  }
}
```

---

### 3. Cursor & VS Code

Add to `.cursor/mcp.json` or `.vscode/mcp.json` (`$0` Free Sandbox):

```json
{
  "mcpServers": {
    "docketgrade": {
      "type": "http",
      "url": "https://docketgrade.com/api/mcp"
    }
  }
}
```

For **Team PRO** full-corpus access, add `"headers": { "Authorization": "Bearer dgmcp_<workspace_key>" }` inside the `"docketgrade"` object.

---

### 4. OpenAI Responses API

Pass DocketGrade as a native remote MCP tool in the OpenAI Responses API:

```json
{
  "type": "mcp",
  "server_label": "docketgrade",
  "server_url": "https://docketgrade.com/api/mcp",
  "require_approval": "never"
}
```

For **Team PRO**, include `"headers": { "Authorization": "Bearer dgmcp_<workspace_key>" }`.

> *Note:* Interactive OAuth 2.1 connector support for ChatGPT Web/App is scheduled for Stage II.

---

## 7 Canonical MCP Tools (`tools/list`)

All 7 tools declare full JSON Schema `outputSchema`, return validated `structuredContent` alongside text `content`, carry `ToolAnnotations` (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`), and pass `npx mcp-tdqs@0.2.0 lint --fail-on warning` with **`0 errors / 0 warnings / 0 notes`**.

| # | Tool Name | Purpose & Provenance Output |
| :-: | :--- | :--- |
| 1 | `docketgrade_search_clinical_evidence` | Retrieve neutral human clinical evidence for a single dietary-supplement ingredient from NIH PubMed Central Open Access studies with TASL attribution, ORCID, CC BY/CC0 license, structured funding/in-kind/COI disclosures, retraction status, SHA-256 `EvidenceAnchors`, and FDA enforcement counters. |
| 2 | `docketgrade_compare_ingredients_versus` | Compare two curated dietary-supplement ingredients side by side across shared NIH PMC human clinical studies, dosing summaries, structured comparison dimensions, and FDA enforcement counters. |
| 3 | `docketgrade_preview_claim_risk_teaser` | Scan a draft supplement label or marketing claim against historical U.S. FDA Warning Letters and return matched challenged-claim precedents with SHA-256 `EvidenceAnchors`, marketing channel tags, and related Title 21 CFR rules. |
| 4 | `docketgrade_lookup_challenged_claims` | Search historical U.S. FDA Warning Letter challenged claims for a named ingredient, returning verbatim FDA-cited quotes, MARCS-CMS IDs, Closeout Letter status, cited Title 21 CFR keys, 21 U.S.C. statutory provisions, and SHA-256 `EvidenceAnchors`. |
| 5 | `docketgrade_lookup_cfr_enforcement` | Retrieve full binding Title 21 CFR regulation text (`up_to_date_as_of 2026-12-10`) with automatic subsection canonicalization and linked U.S. FDA Warning Letter enforcement citations. |
| 6 | `docketgrade_lookup_facility_enforcement` | Resolve a U.S. FDA-regulated brand, contract manufacturer, or CDMO by canonical name, DBA/Formerly alias (e.g., `Muscle Feast, LLC` -> `Nutra Valley LLC`), slug, or MARCS-CMS ID, returning business role classification, full cGMP 21 CFR findings excerpts, challenged claims, 21 U.S.C. citations, and openFDA recall/adverse-event records. |
| 7 | `docketgrade_inspect_source_anchor` | Inspect an immutable `EvidenceAnchor` by exact `anchor_id` to retrieve the verbatim source excerpt (up to 8,192 chars), SHA-256 document hash, provenance scope metadata, cGMP section heading, 3-part PMC funding/supply/COI disclosures, legal disclaimers, and surrounding 2D JATS table grid (`+/- 2` rows). |

---

## `$0` Showcase Sandbox (`3+3`) vs. Full Corpus & Pricing

### What Is Included in the Keyless `$0` RAM Showcase Sandbox

Connect without an account or API key to inspect the complete deterministic **Showcase 3+3** slice live:

- **3 Ingredients (57 unique CC BY/CC0 human clinical trials):** `berberine`, `creatine`, `ashwagandha`
- **1 Curated Head-to-Head Comparison:** `ashwagandha-vs-berberine`
- **3 Regulated Facilities / CDMOs:**
  - `nutra-valley-llc` (alias **`Muscle Feast, LLC`**, MARCS-CMS `#627030`, Closed Out)
  - `supersmart-usa-llc` (MARCS-CMS `#706566`)
  - `purolea-cosmetics-lab` (MARCS-CMS `#722591`, AI-in-cGMP case)
- **22 Full Title 21 CFR Sections** (`up_to_date_as_of: 2026-12-10`) & **299 Immutable SHA-256 `EvidenceAnchors`**
- **Full Catalog Resolution Maps:** resolves all **201** active ingredients and **785** regulated facilities so out-of-sandbox queries return structured `DEMO_SCOPE_RESTRICTED` payloads with free single-record web links (`free_web_urls`) rather than false negatives.

> **Audit Discipline:** Always **treat out-of-sandbox entities as unchecked, not cleared**. A `DEMO_SCOPE_RESTRICTED` response means the entity exists in the full DocketGrade corpus outside the free 3+3 RAM slice — it never means zero FDA enforcement history.

### Open Web Access & Commercial Plans (Annual-Only, Barbell Model)

| Tier | Price | Access & Licensing Scope |
| :--- | :--- | :--- |
| **Public Web & `$0` MCP Sandbox** | **`$0`** | Free single-record web reading across the full public catalog (no login) + keyless 3+3 Remote MCP sandbox. |
| **Single-SKU Audit Pass** | **`$149`** *(one-time, 7 days)* | 1 seat, up to **8** signed SHA-256 `%PDF-1.4` FDA Dossiers, `100%` 14-day credit rollover toward Solo or Team. |
| **Solo Annual** | **`$990/yr`** | 1 seat, full-corpus web FDA Dossiers (`201` ingredients, `M2–M4` matrices), signed `%PDF-1.4` + `.csv` exports. |
| **Team & Full-Corpus Remote MCP** | **`$1,990/yr`** | Up to **5** Workspace seats, full-corpus Remote MCP (`201` ingredients, `785` facilities, `24,420` 21 CFR nodes), signed `%PDF-1.4` + `.csv`, and **Client Deliverables** commercial license (QA/RA consultants, law firms, M&A teams, and agencies may include verbatim citations and dossiers in paid client deliverables with primary source attribution). |

---

## Provenance over Verdict, `0%` PHI & Canonical Links

- **Legal Boundary (*Provenance over Verdict*):** DocketGrade provides informational public federal records (`17 U.S.C. § 105` / `CC0` openFDA) and open-access biomedical literature (`CC BY` / `CC0` NIH PMC) only. It does **not** constitute legal advice, medical advice, label clearance, or a regulatory compliance guarantee.
- **Data Privacy:** DocketGrade MCP processes **`0% PHI`** (Protected Health Information) and **`0% PII`** (Personally Identifiable Information).

**Official Reference Pages:**

- MCP Server Guide & Live Sandbox: https://docketgrade.com/mcp
- Deterministic Provenance Benchmark: https://docketgrade.com/benchmark
- Live Flagship Dossier (Berberine): https://docketgrade.com/docket/berberine
- Open CC BY 4.0 Datasets: https://docketgrade.com/datasets
- Methodology & Provenance Architecture: https://docketgrade.com/methodology
- Plans & Licensing: https://docketgrade.com/pricing
- Publisher: https://verbatimlogic.com
