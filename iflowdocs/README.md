# iflowdocs

**Credential-safe documentation for SAP Cloud Integration (SAP CPI) iFlows — as a GitHub-importable Copilot skill.**

Designed and built by **Tejas Bhagat**.

`iflowdocs` turns an exported `.iflw` file or integration-package ZIP into two documents for every flow:

- a **plain-language explanation** for business readers, and
- a **technical reference** for developers.

Every statement is marked `observed`, `inferred` or `unavailable` and tied to evidence IDs. Credentials found in an export are dropped at parse time, never sent to the AI, and checked again before any document is written.

---

## Why iflowdocs

Documenting SAP CPI flows by hand is slow, and pasting an export into a chat window leaks secrets. Running a web app or installing packages is usually not an option on a locked-down corporate laptop.

iflowdocs is built for that environment:

| Constraint | How iflowdocs handles it |
| --- | --- |
| Only Copilot is allowed | Works as an Agent Skill for GitHub Copilot (VS Code, CLI, cloud agent). A knowledge pack covers Microsoft 365 Copilot. |
| Nothing can be installed | Python 3.10+ standard library only. No `pip install`, no server, no external AI API, no network calls. |
| Exports contain live credentials | Credentials never reach the model, the evidence file or any export — enforced by scripts, not by good intentions. |
| Documentation must be trustworthy | Schema-validated JSON, fixed verifier rule catalogue, evidence IDs, no runtime claims. |

---

## How it works

```
   raw export (.iflw / .zip)
            │
            ▼
   analyze   ──►  evidence/sanitized-evidence.json   (safe to share with AI)
                  private/private-mapping.json       (local only, never shared)
            │
            ▼
   Copilot   ──►  documentation.json   (22 sections per flow, schema 1.1)
            │
            ▼
   verify    ──►  schema + evidence + secrecy + claims rules  →  pass / fail closed
            │
            ▼
   export    ──►  Markdown  ·  print-ready HTML  ·  DOCX
```

1. **Analyze** — the raw export is read in memory, validated, parsed and sanitized into alias-based evidence.
2. **Generate** — Copilot reads only the sanitized evidence and the skill's reference library, then writes `documentation.json`.
3. **Verify** — the verifier checks structure, evidence IDs, leaks, forbidden claims and hygiene. Errors must be fixed.
4. **Export** — the document is rendered and scanned in memory; nothing is written unless verification and scanning pass.

---

## Requirements

- **Python 3.10 or newer** (standard library only).
- **A Copilot surface**:
  - GitHub Copilot (VS Code, CLI or cloud agent) — preferred, it can run the scripts.
  - Microsoft 365 Copilot — knowledge-only path; see [`copilot/m365-copilot/`](copilot/m365-copilot/).
- An `.iflw` file or SAP CPI export/package ZIP.

---

## Install

### GitHub Copilot

**With the GitHub CLI** (after the repo is published):

```bash
gh skill install OWNER/iflowdocs iflowdocs --scope user
```

Use `--scope project` to install into `.github/skills/iflowdocs` for one repository only.

**Manual install** — copy the skill folder to one of these locations:

| Scope | Location |
| --- | --- |
| Personal | `~/.copilot/skills/iflowdocs/` (also `~/.agents/skills/`) |
| Project | `.github/skills/iflowdocs/` (also `.claude/skills/` or `.agents/skills/`) |

The folder must contain `SKILL.md` at its root: copy `skills/iflowdocs/` from this repository.

If you use VS Code, the prompt file `.github/prompts/iflowdocs-document.prompt.md` adds `/iflowdocs-document`.

### Check your setup

```bash
python skills/iflowdocs/scripts/iflowdocs.py doctor
```

---

## Use it

### With Copilot

In a Copilot chat that has shell access to your workspace:

> Document this iFlow: `OrderToERP.iflw`

Copilot loads the `iflowdocs` skill, runs `analyze`, reads only the sanitized evidence, writes `documentation.json`, runs `verify`, fixes any errors, and exports.

Keep raw exports out of the chat and out of the repository. The skill instructs Copilot never to open the raw artifact with its own tools.

### Manually

```bash
# 1. Analyze a single flow or a package
python skills/iflowdocs/scripts/iflowdocs.py analyze OrderToERP.iflw --workdir work/order-to-erp

# 2. Build a ready-to-paste prompt (sanitized evidence only)
python skills/iflowdocs/scripts/iflowdocs.py prompt \
  --workdir work/order-to-erp \
  --out work/order-to-erp/prompt.md

# 3. Generate documentation.json in Copilot, save it as work/order-to-erp/documentation.json

# 4. Verify
python skills/iflowdocs/scripts/iflowdocs.py verify \
  --workdir work/order-to-erp \
  --doc work/order-to-erp/documentation.json \
  --artifact OrderToERP.iflw

# 5. Export
python skills/iflowdocs/scripts/iflowdocs.py export \
  --workdir work/order-to-erp \
  --doc work/order-to-erp/documentation.json \
  --artifact OrderToERP.iflw \
  --format html --out work/order-to-erp/report.html --diagram
```

### Packages with several flows

Every flow in the evidence must be documented. Generate one file per flow, then combine:

```bash
python skills/iflowdocs/scripts/iflowdocs.py prompt --workdir work/pkg --flow flow-0001 --out work/pkg/prompt-flow-0001.md
# ... save each result as work/pkg/docs/flow-0001.json, flow-0002.json, ...

python skills/iflowdocs/scripts/iflowdocs.py merge \
  --workdir work/pkg --docs work/pkg/docs --out work/pkg/documentation.json
```

---

## Command reference

| Command | What it does |
| --- | --- |
| `analyze <artifact> --workdir <dir>` | Validate, parse and sanitize an `.iflw` or `.zip`. Writes `evidence/sanitized-evidence.json`, `evidence/manifest.json` and `private/private-mapping.json`. |
| `prompt --workdir <dir> [--flow flow-0001]` | Preflight-scans and writes one Markdown prompt: instructions, schema, evidence. Refuses on any leak finding. |
| `merge --workdir <dir> --docs <file-or-dir> --out <file>` | Combines single-flow `documentation.json` files into one document covering every flow. |
| `verify --workdir <dir> --doc <file> --artifact <original>` | Runs the full rule catalogue (structure, evidence, secrecy, claims, warnings). Writes `verification.json`. |
| `export --workdir <dir> --doc <file> --artifact <original> --format md\|html\|docx --out <file>` | Re-verifies, renders, scans the rendered output, then writes. Refuses unless everything passes. Options: `--diagram`, `--labels`, `--title "<text>"`. |
| `scan <file> [--artifact <original>] [--text "<string>"]` | Standalone leak scan for any Markdown, HTML, DOCX or JSON file before sharing. Never echoes matched text. |
| `doctor` | Reports Python version, skill root resolution, required files and self-check status. |

**Exit codes:** `0` success · `2` usage error · `3` artifact rejected (invalid or unsafe input) · `4` verification or scan failed.

### Useful flags and defaults

- `analyze`: `--max-upload-mb 10`, `--max-extracted-mb 50`, `--max-entries 500`, `--max-ratio 100`, `--max-depth 3`.
- Evidence caps: 96 KB per flow, 1 MB per package. Exceeding a cap is a hard error — evidence is never silently truncated. Split large packages into single `.iflw` files.
- Any invalid `.iflw` in a package rejects the whole package (fail closed); the failing archive entry is reported on stderr.
- `--labels` inserts vetted display names from the local mapping into statement text at export time. Off by default; evidence IDs stay aliases.
- `--diagram` adds a Mermaid flowchart generated only from observed graph edges.

---

## Credential safety

Credential handling is the core requirement of iflowdocs and is enforced in three independent layers.

**1 — Never collect**
- SAP properties whose key looks sensitive (`password`, `secret`, `token`, `apikey`, `credential`, `authorization`, `clientSecret`, `connectionString`, `keystore`, `certificate`, `host`, `url`, `endpoint`, …) have their values discarded during parsing; only flags survive.
- Externalised `{{...}}` values are flagged, never copied.
- Resource files (Groovy, JavaScript, XSLT, `.mmap`, `.xsd`, `.wsdl`, `.jar`, binaries) are never opened for content. Only aliased names, type, size and reference counts are recorded.
- `parameters.prop` values are never read.
- Names, descriptions, endpoints and values never enter the sanitized evidence — only allowlisted enums, counts, aliases and flags.

**2 — Never send**
- The only model input is `sanitized-evidence.json` (or the generated prompt containing it).
- `prompt` runs the leak scanner over the complete rendered prompt before writing it.
- `private-mapping.json`, the raw artifact and verification internals are never included in prompts.

**3 — Never publish**
- `verify` re-harvests a secret corpus from the artifact in memory (never written to disk) and scans every string: exact matches, partial secret fragments, generic secret patterns, high-entropy tokens, URLs, hostnames, IP addresses, e-mail addresses, original names, credential alias names and placeholders.
- `export` re-verifies, renders in memory and scans every rendered part before writing.
- `scan` checks any finished file. Report entries show rule ID, JSON path and category only — never the matched value.

Repositories should never contain real SAP exports, credentials or `.env` files. Use the synthetic fixture in `skills/iflowdocs/examples/` to try the skill safely.

---

## Output

| Format | Notes |
| --- | --- |
| **Markdown** `.md` | Cover block, per-flow sections in order, classification badges, evidence IDs, optional Mermaid diagram. |
| **HTML** `.html` | Single self-contained file, A4 print layout, system fonts (works offline), blue accent for the plain-language explanation and violet for the technical reference. Print to PDF from any browser. |
| **DOCX** `.docx` | Native OOXML built with the standard library; A4 page, styled headings, classification runs, footer with page numbers and the `iflowdocs` brand line. |

Every export carries the `iflowdocs` brand line only — no developer details, contact information or original file path.

---

## Documentation contract

- Schema version **1.1**; sanitized evidence schema version **1.0**.
- Per flow: **11 plain-language sections** (`introduction`, `purpose`, `systems_involved`, `working_principle`, `step_by_step_workflow`, `data_handling`, `decision_making`, `data_transformation`, `error_handling`, `business_use_cases`, `overall_summary`) and **11 technical sections** (`overview`, `architecture`, `connectivity`, `message_processing`, `routing`, `transformations`, `exception_handling`, `resources`, `configuration`, `security`, `limitations`).
- Statements: `text` (plain text, 1–1200 characters), `classification` (`observed` | `inferred` | `unavailable`), `evidence_ids` (up to 20 valid aliases from the same flow; required for `observed` and `inferred`).
- Verifier rule catalogue: structural `E001–E013`, secrecy `S001–S007`, claims/hygiene `C001–C003`, advisory `W001–W006`.
- Full rules: [`skills/iflowdocs/references/`](skills/iflowdocs/references/).

---

## Repository layout

```
iflowdocs/
├── README.md                  · this file
├── LICENSE                    · MIT © 2026 Tejas Bhagat
├── SECURITY.md                · credential-handling model and reporting
├── CHANGELOG.md
├── docs/
│   ├── architecture.md        · pipeline and trust boundaries
│   └── copilot-setup.md       · GitHub Copilot and Microsoft 365 Copilot setup
├── .github/
│   ├── prompts/               · VS Code prompt file (/iflowdocs-document)
│   └── workflows/validate.yml · CI: tests, secret scan, skill lint
├── copilot/m365-copilot/      · paste-ready instructions + knowledge files
└── skills/iflowdocs/          · THE SKILL
    ├── SKILL.md               · agent instructions
    ├── scripts/               · iflowdocs.py + iflowdocs_lib/ (stdlib only)
    ├── references/            · writing standard, redaction rules, patterns, diagrams
    ├── assets/                · JSON schema, prompt templates, report.css
    ├── examples/              · synthetic .iflw, package ZIP, sample outputs
    └── tests/                 · unittest suite and fixtures
```

---

## Microsoft 365 Copilot

Microsoft 365 Copilot agents cannot run local scripts. The pack in [`copilot/m365-copilot/`](copilot/m365-copilot/) gives you paste-ready agent instructions and knowledge files:

1. Run `analyze` locally and share **only** `evidence/sanitized-evidence.json` with the agent.
2. The agent returns `documentation.json`.
3. Run `verify` and `export` locally.

The agent instructions state plainly that the agent must refuse raw artifacts and secrets.

---

## Testing

```bash
python -m unittest discover -s skills/iflowdocs/tests -v
```

The suite covers archive and XML rejection, sanitization, evidence fixtures, the documentation schema, each leak-scanning rule, forbidden claims, and the validity and cleanliness of Markdown, HTML and DOCX exports.

---

## Limitations

- iflowdocs performs **static analysis**. It describes what the export contains, not what happens at runtime. It does not connect to a tenant, deploy flows or execute scripts.
- The verifier is a guardrail against accidental disclosure, not a formal security audit. Treat it as a strong safety net, not a guarantee.
- Sanitized evidence uses aliases. Use `--labels` if readability matters and the display names are safe to share.
- HTML is print-ready for PDF; there is no separate PDF writer.

---

## License

MIT © 2026 Tejas Bhagat. See [`LICENSE`](LICENSE).
