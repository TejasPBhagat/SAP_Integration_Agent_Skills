<div align="center">

# 🔐 iflowdocs

### Credential-safe documentation for SAP Cloud Integration (SAP CPI) iFlows

A GitHub-importable Copilot skill, designed and built by **Tejas Bhagat**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-2ea44f)
![Network](https://img.shields.io/badge/network_calls-none-2ea44f)
![Schema](https://img.shields.io/badge/schema-1.1-8957e5)
![License](https://img.shields.io/badge/license-MIT-blue)

[Quick start](#-quick-start) · [How it works](#-how-it-works) · [Guide](#-usage-guide) · [Commands](#-command-reference) · [Safety](#-credential-safety) · [Troubleshooting](#-troubleshooting)

</div>

---

## ✨ What you get

`iflowdocs` turns an exported `.iflw` file or integration-package ZIP into two views of every flow:

| 👔 Plain-language explanation | 🛠️ Technical reference |
| :--- | :--- |
| For business readers | For developers |
| 11 sections: purpose, systems, workflow, data handling, decisions and more | 11 sections: architecture, connectivity, routing, transformations, security and more |

Every statement is marked and tied to evidence IDs:

| Mark | Evidence IDs |
| :--- | :--- |
| 🟢 `observed` | Required |
| 🟡 `inferred` | Required |
| ⚪ `unavailable` | Optional |

## 🎯 Why iflowdocs

Documenting SAP CPI flows by hand is slow, and pasting an export into a chat window leaks secrets. Running a web app or installing packages is usually not an option on a locked-down corporate laptop.

| Constraint | How iflowdocs handles it |
| :--- | :--- |
| 🤖 Only Copilot is allowed | Agent Skill for GitHub Copilot (VS Code, CLI, cloud agent). A knowledge pack covers Microsoft 365 Copilot. |
| 📦 Nothing can be installed | Python 3.10+ standard library only. No `pip install`, no server, no external AI API, no network calls. |
| 🔑 Exports contain live credentials | Scripts drop credentials at parse time and check again before any document is written. |
| ✅ Documentation must be trustworthy | Schema-validated JSON, fixed verifier rule catalogue, evidence IDs, no runtime claims. |

---

## 🧭 How it works

```mermaid
flowchart TD
    RAW["📥 Raw export<br/>.iflw or .zip"] --> A["1 · analyze<br/>validate, parse, sanitize"]
    A --> EV["🟢 sanitized-evidence.json<br/>safe to share with AI"]
    A --> PM["🔴 private-mapping.json<br/>local only, never shared"]
    EV --> G["2 · Copilot<br/>writes documentation.json"]
    G --> V{"3 · verify"}
    V -- "errors" --> G
    V -- "pass" --> X["4 · export<br/>render and scan in memory"]
    X --> OUT["📄 Markdown · HTML · DOCX"]

    classDef safe fill:#dafbe1,stroke:#1a7f37,color:#0a3622
    classDef private fill:#ffebe9,stroke:#cf222e,color:#5c0a12
    class EV,OUT safe
    class RAW,PM private
```

| Step | What happens | Fails closed when |
| :--- | :--- | :--- |
| **1. Analyze** | The export is read in memory, validated, parsed and sanitized into alias-based evidence. | Input is invalid or unsafe |
| **2. Generate** | Copilot reads only the sanitized evidence and the skill's reference library. | |
| **3. Verify** | Checks structure, evidence IDs, leaks, forbidden claims and hygiene. | Any error remains |
| **4. Export** | The document is rendered and scanned in memory. | Verification or scanning fails |

---

## 🚀 Quick start

**You need:** Python 3.10+, a Copilot surface, and an `.iflw` file or SAP CPI export ZIP.

**① Get the skill.** Copy `skills/iflowdocs/` to `~/.copilot/skills/iflowdocs/`.

**② Check your setup** (from the repository root):

```bash
python skills/iflowdocs/scripts/iflowdocs.py doctor
```

**③ Ask Copilot**, in a chat with shell access to your workspace:

> Document this iFlow: `OrderToERP.iflw`

> [!IMPORTANT]
> Give Copilot the file **name**, not its contents. Keep raw exports out of the chat and out of the repository.

> [!TIP]
> First time? Try it on the synthetic fixture in `skills/iflowdocs/examples/`.

---

## 🧩 Install options

### Which path is yours?

```mermaid
flowchart TD
    Q{"Can your Copilot<br/>run local scripts?"}
    Q -- "Yes: VS Code, CLI, cloud agent" --> GH["GitHub Copilot skill<br/>(preferred)"]
    Q -- "No: Microsoft 365 Copilot" --> M365["Knowledge pack<br/>you run the scripts"]
```

<details>
<summary><b>GitHub Copilot: install with the GitHub CLI</b></summary>

After the repository is published (replace `OWNER`):

```bash
gh skill install OWNER/iflowdocs iflowdocs --scope user
```

Use `--scope project` to install into `.github/skills/iflowdocs` for one repository only.

</details>

<details>
<summary><b>GitHub Copilot: manual install</b></summary>

Copy `skills/iflowdocs/` to one of these locations. `SKILL.md` must sit at the folder's root.

| Scope | Location |
| :--- | :--- |
| Personal | `~/.copilot/skills/iflowdocs/` (also `~/.agents/skills/`) |
| Project | `.github/skills/iflowdocs/` (also `.claude/skills/` or `.agents/skills/`) |

In VS Code, `.github/prompts/iflowdocs-document.prompt.md` adds `/iflowdocs-document`.

</details>

<details>
<summary><b>Microsoft 365 Copilot: knowledge-only path</b></summary>

M365 Copilot agents cannot run local scripts. [`copilot/m365-copilot/`](copilot/m365-copilot/) has paste-ready agent instructions and knowledge files.

1. Run `analyze` locally and share **only** `evidence/sanitized-evidence.json` with the agent.
2. The agent returns `documentation.json`.
3. Run `verify` and `export` locally.

The agent instructions tell the agent to refuse raw artifacts and secrets.

</details>

---

## 📘 Usage guide

### Option A: let Copilot drive

```mermaid
sequenceDiagram
    actor You
    participant C as Copilot
    participant S as Local scripts
    You->>C: Document this iFlow
    C->>S: analyze
    S-->>C: sanitized evidence
    C->>C: write documentation.json
    loop until errors are fixed
        C->>S: verify
        S-->>C: findings
    end
    C->>S: export
    S-->>You: finished document
```

### Option B: run it manually

**1. Analyze** a single flow or a package:

```bash
python skills/iflowdocs/scripts/iflowdocs.py analyze OrderToERP.iflw --workdir work/order-to-erp
```

**2. Build a ready-to-paste prompt** (sanitized evidence only):

```bash
python skills/iflowdocs/scripts/iflowdocs.py prompt \
  --workdir work/order-to-erp \
  --out work/order-to-erp/prompt.md
```

**3. Generate** `documentation.json` in Copilot and save it as `work/order-to-erp/documentation.json`.

**4. Verify:**

```bash
python skills/iflowdocs/scripts/iflowdocs.py verify \
  --workdir work/order-to-erp \
  --doc work/order-to-erp/documentation.json \
  --artifact OrderToERP.iflw
```

**5. Export:**

```bash
python skills/iflowdocs/scripts/iflowdocs.py export \
  --workdir work/order-to-erp \
  --doc work/order-to-erp/documentation.json \
  --artifact OrderToERP.iflw \
  --format html --out work/order-to-erp/report.html --diagram
```

### 📚 Packages with several flows

Every flow in the evidence must be documented. Generate one file per flow, then combine them.

```mermaid
flowchart LR
    P["Package evidence"] --> F1["flow-0001.json"]
    P --> F2["flow-0002.json"]
    P --> F3["flow-000N.json"]
    F1 & F2 & F3 --> M["merge"] --> D["documentation.json"]
```

```bash
# Repeat for each flow, saving results as work/pkg/docs/flow-0001.json, flow-0002.json, ...
python skills/iflowdocs/scripts/iflowdocs.py prompt --workdir work/pkg --flow flow-0001 --out work/pkg/prompt-flow-0001.md

# Combine
python skills/iflowdocs/scripts/iflowdocs.py merge \
  --workdir work/pkg --docs work/pkg/docs --out work/pkg/documentation.json
```

---

## 🧰 Command reference

| Command | What it does |
| :--- | :--- |
| `analyze <artifact> --workdir <dir>` | Validates, parses and sanitizes an `.iflw` or `.zip`. Writes `evidence/sanitized-evidence.json`, `evidence/manifest.json` and `private/private-mapping.json`. |
| `prompt --workdir <dir> [--flow flow-0001]` | Preflight-scans and writes one Markdown prompt: instructions, schema, evidence. Refuses on any leak finding. |
| `merge --workdir <dir> --docs <file-or-dir> --out <file>` | Combines single-flow `documentation.json` files into one document covering every flow. |
| `verify --workdir <dir> --doc <file> --artifact <original>` | Runs the full rule catalogue. Writes `verification.json`. |
| `export --workdir <dir> --doc <file> --artifact <original> --format md\|html\|docx --out <file>` | Re-verifies, renders, scans, then writes. Options: `--diagram`, `--labels`, `--title "<text>"`. |
| `scan <file> [--artifact <original>] [--text "<string>"]` | Standalone leak scan for Markdown, HTML, DOCX or JSON. Never echoes matched text. |
| `doctor` | Reports Python version, skill root resolution, required files and self-check status. |

<details>
<summary><b>Flags, limits and defaults</b></summary>

| Setting | Default |
| :--- | :--- |
| `--max-upload-mb` | 10 |
| `--max-extracted-mb` | 50 |
| `--max-entries` | 500 |
| `--max-ratio` | 100 |
| `--max-depth` | 3 |
| Evidence cap per flow | 96 KB |
| Evidence cap per package | 1 MB |

- `--labels` inserts vetted display names from the local mapping into statement text at export time. Off by default; evidence IDs stay aliases.
- `--diagram` adds a Mermaid flowchart generated only from observed graph edges.

</details>

---

## 🛡 Credential safety

Credential handling is the core requirement, enforced in three layers.

```mermaid
flowchart LR
    L1["🧹 Layer 1<br/><b>Never collect</b><br/>analyze"] --> L2["🚫 Layer 2<br/><b>Never send</b><br/>prompt"] --> L3["🔍 Layer 3<br/><b>Never publish</b><br/>verify · export · scan"]
```

<details open>
<summary><b>Layer 1: never collect</b></summary>

- Values of sensitive-looking SAP property keys (`password`, `secret`, `token`, `apikey`, `credential`, `authorization`, `clientSecret`, `connectionString`, `keystore`, `certificate`, `host`, `url`, `endpoint`, …) are discarded during parsing; only flags survive.
- Externalised `{{...}}` values are flagged, never copied.
- Resource files (Groovy, JavaScript, XSLT, `.mmap`, `.xsd`, `.wsdl`, `.jar`, binaries) are never opened for content. Only aliased names, type, size and reference counts are recorded.
- `parameters.prop` values are never read.
- Names, descriptions, endpoints and values never enter the sanitized evidence, only allowlisted enums, counts, aliases and flags.

</details>

<details>
<summary><b>Layer 2: never send</b></summary>

- The only model input is `sanitized-evidence.json` (or the generated prompt containing it).
- `prompt` runs the leak scanner over the complete rendered prompt before writing it.
- `private-mapping.json`, the raw artifact and verification internals are never included in prompts.

</details>

<details>
<summary><b>Layer 3: never publish</b></summary>

- `verify` re-harvests a secret corpus from the artifact in memory (never written to disk) and scans every string: exact matches, partial secret fragments, generic secret patterns, high-entropy tokens, URLs, hostnames, IP addresses, e-mail addresses, original names, credential alias names and placeholders.
- `export` re-verifies, renders in memory and scans every rendered part before writing.
- `scan` checks any finished file. Reports show rule ID, JSON path and category only, never the matched value.

</details>

> [!WARNING]
> Never commit real SAP exports, credentials or `.env` files. The scripts control what goes into evidence and prompts, but an agent with shell access is only *instructed* not to open the raw export. Keep sensitive exports outside the workspace where possible.

---

## 📄 Output formats

| Format | Best for | Notes |
| :--- | :--- | :--- |
| **Markdown** `.md` | Repos and wikis | Cover block, ordered per-flow sections, classification badges, evidence IDs, optional Mermaid diagram. |
| **HTML** `.html` | Sharing and PDF | Single self-contained file, A4 print layout, system fonts (works offline), blue accent for plain language, violet for technical. Print to PDF from any browser. |
| **DOCX** `.docx` | Word users | Native OOXML from the standard library; A4, styled headings, classification runs, footer with page numbers and brand line. |

Every export carries the `iflowdocs` brand line only: no developer details, contact information or original file path.

<details>
<summary><b>Documentation contract (schema 1.1)</b></summary>

- Sanitized evidence schema version: **1.0**.
- **Plain-language sections:** `introduction`, `purpose`, `systems_involved`, `working_principle`, `step_by_step_workflow`, `data_handling`, `decision_making`, `data_transformation`, `error_handling`, `business_use_cases`, `overall_summary`.
- **Technical sections:** `overview`, `architecture`, `connectivity`, `message_processing`, `routing`, `transformations`, `exception_handling`, `resources`, `configuration`, `security`, `limitations`.
- **Statements:** `text` (plain, 1–1200 characters), `classification` (`observed` | `inferred` | `unavailable`), `evidence_ids` (up to 20 valid aliases from the same flow; required for `observed` and `inferred`).
- **Verifier rules:** structural `E001–E013`, secrecy `S001–S007`, claims/hygiene `C001–C003`, advisory `W001–W006`.
- Full rules: [`skills/iflowdocs/references/`](skills/iflowdocs/references/).

</details>

---

## 🩺 Troubleshooting

| Exit code | Meaning | What to do |
| :---: | :--- | :--- |
| `0` | Success | Nothing. |
| `2` | Usage error | Check the arguments against the command reference. |
| `3` | Artifact rejected | The input is invalid or unsafe. For packages, stderr names the failing archive entry. |
| `4` | Verification or scan failed | Fix the reported rule IDs, then run `verify` again. |

- **One bad flow rejects the whole package.** Any invalid `.iflw` fails the package by design.
- **Evidence cap exceeded?** Evidence is never silently truncated. Split the package into single `.iflw` files.
- **Skill not working?** Run `doctor`, and check that `SKILL.md` is at the root of the skill folder.

---

## 🗂 Repository layout

```
iflowdocs/
├── README.md                  · this file
├── LICENSE                    · MIT © 2026 Tejas Bhagat
├── SECURITY.md                · credential-handling model and reporting
├── CHANGELOG.md
├── docs/
│   ├── architecture.md        · pipeline and trust boundaries
│   └── copilot-setup.md       · GitHub Copilot and M365 Copilot setup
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

## 🧪 Testing

```bash
python -m unittest discover -s skills/iflowdocs/tests -v
```

Covers archive and XML rejection, sanitization, evidence fixtures, the documentation schema, each leak-scanning rule, forbidden claims, and the validity and cleanliness of Markdown, HTML and DOCX exports.

## ⚠️ Limitations

- **Static analysis only.** It describes what the export contains, not runtime behavior. It does not connect to a tenant, deploy flows or execute scripts.
- **A guardrail, not an audit.** The verifier protects against accidental disclosure but is not a guarantee.
- **Aliases by default.** Use `--labels` if readability matters and the display names are safe to share.
- **No separate PDF writer.** Print the HTML to PDF.

---

<div align="center">

**MIT © 2026 Tejas Bhagat** · See [`LICENSE`](LICENSE)

</div>
