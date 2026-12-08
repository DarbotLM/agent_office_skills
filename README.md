# Office Document Skills for Claude Code

Professional Office document creation and editing workflows for the command line, powered by Claude Code.

## What is this?

This repository packages the same Office document manipulation skills used by [Claude desktop](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude) for use with [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) (the CLI version). You get the full power of Claude's document creation capabilities in your terminal, ready to integrate with scripts, CI/CD pipelines, or automated workflows.

## Supported Formats

- **PowerPoint (PPTX)** - Create presentations from scratch or templates, with HTML-to-PPTX conversion
- **Word (DOCX)** - Edit documents with tracked changes, OOXML manipulation, redlining workflows
- **Excel (XLSX)** - Build financial models with formulas, formatting, and zero-error validation
- **PDF** - Fill forms, merge documents, extract data, convert to images

## Key Capabilities

### PowerPoint

- **HTML-to-PPTX conversion** - Design slides in HTML/CSS, render to PPTX with full formatting
- **Template-based creation** - Rearrange slides, replace text with JSON, preserve formatting
- **Visual validation** - Generate thumbnail grids to catch text cutoff and layout issues
- **OOXML editing** - Direct XML manipulation for precise control

### Word

- **Tracked changes (redlining)** - Professional document editing with change tracking
- **OOXML manipulation** - Add comments, modify structure, preserve formatting
- **Text extraction** - Export content with tracked changes preserved

### Excel

- **Formula-based models** - Working formulas with zero-error requirement
- **Professional formatting** - Color-coded inputs/formulas, custom number formats
- **Data validation** - Years as text, zeros formatted as "-", proper cell styling

### PDF

- **Form filling** - Populate fillable PDFs programmatically
- **Document merging** - Combine multiple PDFs
- **Format conversion** - PPTX to PDF, PDF to images
- **Data extraction** - Pull information from PDF forms and documents

## Getting Started

### Prerequisites

Use Node.js 20.9.0 or newer for the JavaScript helpers (a supported LTS
release is recommended). Patched Sharp releases require this minimum.

```bash
# Python dependencies
venv/bin/pip install -r requirements.txt

# Node.js dependencies (for html2pptx helpers)
npm install

# Browser rendering dependency for html2pptx
# Ensure copilotbrowser is resolvable, or set COPILOTBROWSER_MODULE_PATH
# to the copilotbrowser package checkout before running the HTML renderer.

# System tools (usually pre-installed)
# - LibreOffice (soffice)
# - Poppler (pdftoppm)
```

### Using with Claude Code

Simply tell Claude Code what you want to create:

```
> Create a quarterly sales presentation with 5 slides
> Create a powerpoint presentation based on @input/slide_notes.txt
> Edit this Word document and add tracked changes
> Build an Excel financial model for budget projections
> Fill out this PDF form with data from this JSON
```

Claude Code will:

1. Check if a skill exists for your task
2. Read the appropriate `SKILL.md` workflow
3. Execute the workflow step-by-step
4. Save all outputs to `outputs/<document-name>/`

### Manual Usage

All scripts can also be run directly:

```bash
# Create PowerPoint thumbnail grid
venv/bin/python public/pptx/scripts/thumbnail.py template.pptx outputs/review/thumbnails

# Rearrange slides
venv/bin/python public/pptx/scripts/rearrange.py template.pptx outputs/deck/final.pptx 0,5,5,12,3

# Extract text inventory
venv/bin/python public/pptx/scripts/inventory.py deck.pptx outputs/deck/inventory.json

# Replace text from JSON
venv/bin/python public/pptx/scripts/replace.py input.pptx outputs/deck/replacements.json outputs/deck/output.pptx
```

## Repository Structure

```
public/
├── pptx/           # PowerPoint workflows
│   ├── SKILL.md    # Main workflow documentation
│   ├── html2pptx.md # HTML-to-PPTX guide
│   ├── ooxml.md    # OOXML editing guide
│   └── scripts/    # Python/JS utilities
├── docx/           # Word workflows
├── pdf/            # PDF workflows
└── xlsx/           # Excel workflows

outputs/            # Your generated documents (gitignored)
└── <project-name>/ # One directory per document
```

## How It Works

Each format has a `SKILL.md` file that defines the workflow. Claude Code:

1. **Checks for skills** - Before writing custom code, checks if a skill exists
2. **Reads the skill** - Loads the complete workflow from `SKILL.md`
3. **Follows the workflow** - Executes each step precisely
4. **Validates outputs** - Runs validation scripts (OOXML formats)
5. **Organizes files** - All outputs go to `outputs/<document-name>/`

```mermaid
flowchart LR
    Request[User request] --> Skill[Read the relevant SKILL.md]
    Skill --> Browser[copilotbrowser-backed HTML rendering]
    Skill --> Extract[markitdown extraction]
    Skill --> OOXML[OOXML unpack and validate]
    Browser --> Output[outputs/<document-name>/]
    Extract --> Output
    OOXML --> Output
```

### Example: Creating a Presentation from Template

```bash
# 1. Extract template text
venv/bin/python -m markitdown template.pptx

# 2. Generate thumbnails
venv/bin/python public/pptx/scripts/thumbnail.py template.pptx outputs/sales-deck/thumbnails

# 3. Rearrange slides
venv/bin/python public/pptx/scripts/rearrange.py template.pptx outputs/sales-deck/working.pptx 0,15,15,23,8

# 4. Extract text inventory
venv/bin/python public/pptx/scripts/inventory.py outputs/sales-deck/working.pptx outputs/sales-deck/inventory.json

# 5. Generate replacement JSON (with formatting)
# Creates outputs/sales-deck/replacements.json

# 6. Apply replacements
venv/bin/python public/pptx/scripts/replace.py outputs/sales-deck/working.pptx outputs/sales-deck/replacements.json outputs/sales-deck/final.pptx
```

Claude Code handles all these steps automatically when you ask it to create a presentation.

## Why Use This?

### Desktop/Web Claude is Great For

- Interactive document creation
- Visual feedback during creation

### Claude Code is Great For

- **Automation** - Generate monthly reports, process batches of documents
- **Custom workflows** - Combine with other tools (databases, APIs, scripts)
- **Server environments** - Run headless without desktop GUI
- **Template iteration** - Rapidly test changes to document templates

## Use Cases

- **Automated reporting** - Generate weekly/monthly presentations from database data
- **Batch processing** - Convert 100 HTML pages to PPTX slides
- Create sales decks based on product data you pulled from a RAG system
- **Document pipelines** - Pull data → populate Excel → generate PDF → email
- **API integration** - Webhook triggers document generation
- learn how to build similar agents for other tasks

## Documentation

- **Getting started**: See `CLAUDE.md` for repository conventions
- **Workflows**: Each `public/*/SKILL.md` defines complete workflows
- **Skills system**: `skills-system.md` explains the skills-check pattern
- **Claude Code docs**: [docs.claude.com/claude-code](https://docs.claude.com/en/docs/claude-code/overview)
- **Desktop version**: [Create and edit files with Claude](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)

## Output Directory Convention

All generated files go to `outputs/<document-name>/`:

```
outputs/
├── quarterly-sales-report/
│   ├── final.pptx
│   ├── thumbnails_grid.png
│   ├── inventory.json
│   └── replacements.json
├── employee-handbook/
│   ├── handbook.docx
│   └── unpacked/
└── budget-2024/
    └── budget.xlsx
```

This keeps your working directory clean and makes automation easier.

## Attribution

Most scripts and workflows in this repository come directly from Claude (Anthropic's AI assistant) and are included here verbatim. If Anthropic wishes for this repository to be taken down, please contact me and I will comply immediately.

## Contributing

### Security remediation (#63, 2026-12-08)

The dependency audit identified five high-severity advisories:

| Dependency | Advisory | Exposure and remediation |
| --- | --- | --- |
| Sharp | [GHSA-f88m-g3jw-g9cj](https://github.com/advisories/GHSA-f88m-g3jw-g9cj) | Native libvips vulnerabilities; upgraded to 0.35.6. |
| Sharp | [GHSA-rgj7-g3m4-5g8c](https://github.com/advisories/GHSA-rgj7-g3m4-5g8c) | Native libheif memory-safety vulnerabilities; upgraded to 0.35.6. |
| Sharp | [GHSA-wq5f-xc86-pv6w](https://github.com/advisories/GHSA-wq5f-xc86-pv6w) | Native librsvg use-after-free; upgraded to 0.35.6. |
| image-size | [GHSA-5p2g-fcmc-qvqq](https://github.com/advisories/GHSA-5p2g-fcmc-qvqq) | JXL/HEIF parser infinite loops; overridden to 2.0.4 under PptxGenJS. |
| image-size | [GHSA-w3rx-r6r6-pgpr](https://github.com/advisories/GHSA-w3rx-r6r6-pgpr) | ICNS parser infinite loop; overridden to 2.0.4 under PptxGenJS. |

Sharp processes images in the HTML-to-PPTX helpers, so malicious image input
can reach its native decoders when the affected format is processed.
`image-size` is a transitive production dependency of PptxGenJS; its affected
parsers can hang on crafted input, although no active call was found in the
installed PptxGenJS CommonJS bundle. Both dependency paths are patched rather
than accepting risk. The scoped override is necessary because PptxGenJS 4.0.1
still declares `image-size ^1.2.1`; 2.0.4 retains the buffer API and avoids
the Node 22 minimum of newer image-size releases. Do not remove the override
until the upstream dependency range is patched.

Validation:

```bash
npm ci
npm audit
venv/bin/pip install -r requirements.txt
venv/bin/pip check
venv/bin/python -m unittest discover -s public/pdf/scripts -p '*_test.py' -v
git diff --check
```

These checks passed: npm reported **0 vulnerabilities**, pip reported no broken
requirements, and all **10 PDF tests passed**. An in-memory compatibility check
also passed Sharp SVG-to-PNG conversion, resizing/metadata, image-size buffer
dimensions, and PptxGenJS image embedding/PPTX serialization. No npm build,
lint, or test scripts are defined. Full browser rendering and LibreOffice
conversion were not validated because those runtime tools were unavailable.
Python dependency consistency is not a Python vulnerability audit.

Inventory and closure remain owner actions for **@dayour** on
[issue #63](https://github.com/DarbotLM/agent_office_skills/issues/63):

- The only open PR at inventory time was this campaign's
  [draft PR #64](https://github.com/DarbotLM/agent_office_skills/pull/64);
  there were no Dependabot PRs or other PRs to remediate.
- Live [Dependabot](https://github.com/DarbotLM/agent_office_skills/security/dependabot),
  [code-scanning](https://github.com/DarbotLM/agent_office_skills/security/code-scanning),
  and [secret-scanning](https://github.com/DarbotLM/agent_office_skills/security/secret-scanning)
  inventories were blocked by HTTP 403. The issue's counts (5/0/0) are therefore
  unverified, not refreshed counts; five npm advisories do not establish a
  one-to-one mapping to those five Dependabot alerts.
- The [inspected PR CodeQL run](https://github.com/DarbotLM/agent_office_skills/actions/runs/48179918093)
  passed all three language jobs. Later status runs passed after historical
  failures; the [latest historical failure](https://github.com/DarbotLM/agent_office_skills/actions/runs/25991402434)
  has expired logs (HTTP 410), so it was not rerun or changed speculatively.
- No alerts were dismissed, risks accepted, protections bypassed, or PRs merged.
  Refresh protected inventories after merge, attach individual alert and commit
  links and current-head check results to #63, and close it only after review,
  required checks, and any remaining findings are resolved.

This is a skills repository. To add capabilities:

1. Add scripts to `public/<format>/scripts/`
2. Document in the appropriate `SKILL.md`
3. Update `CLAUDE.md` with new commands
4. Ensure validation scripts pass
