# Weekly Grocery List Automation

Lightweight automation that collects weekly grocery requirements from two people via email,
assembles a final shopping list, and publishes it to a shared Google Doc.

The system runs on a weekly schedule and maintains only a single active session at a time.

## Architecture

```mermaid
flowchart TD
    CS[("☁️ Cloud Scheduler\n(weekly cron)")]
    CF_START["Cloud Function\nstart-session"]
    CF_EMAIL["Cloud Function\nprocess-email"]
    CF_FINAL["Cloud Function\nfinalize"]
    GD[("Google Drive\nshopping_config.json\nshopping_session.json")]
    GM["Gmail API"]
    GEM["Gemini 2.5 Flash"]
    GDOC["Google Docs API\n(shared shopping list)"]
    UA["Person A"]
    UB["Person B"]

    CS -->|"weekly trigger"| CF_START
    CF_START -->|"delete old session\nload catalog"| GD
    CF_START -->|"email Person A & B"| GM
    GM -->|"delivers"| UA
    GM -->|"delivers"| UB

    UA -->|"replies"| GM
    UB -->|"replies"| GM
    GM -->|"push / poll webhook"| CF_EMAIL

    CF_EMAIL -->|"load session"| GD
    CF_EMAIL -->|"parse email"| GEM
    GEM -->|"extracted intent"| CF_EMAIL
    CF_EMAIL -->|"save updated session"| GD
    CF_EMAIL -->|"follow-up / confirm"| GM

    CF_EMAIL -->|"both complete?"| DONE{Both\ndone?}
    DONE -->|"no — wait"| GM
    DONE -->|"yes"| CF_FINAL

    CF_FINAL -->|"load session & catalog"| GD
    CF_FINAL -->|"overwrite doc"| GDOC
    CF_FINAL -->|"email final list"| GM
    CF_FINAL -->|"delete session"| GD
```

## User Flow

1. Weekly scheduled trigger starts a new shopping session.
2. Previous session state is deleted.
3. System loads product catalog from `shopping_config.json` on Google Drive.
4. System emails Person A and Person B independently.
5. Users reply naturally via email.
6. Gemini extracts quantity changes, skipped products, newly requested products, and completion intent.
7. For new products, the system asks for store, section (optional), usual quantity, and whether to save to the catalog.
8. Conversation continues until each user signals completion ("DONE", "that's all", etc.).
9. When both users are complete: merge "always buy" items with requested items, sort by shop.position → section.position → product.position (resolved via `shopping/shops.json`), generate the final shopping list, overwrite the shared Google Doc, and optionally email the list.
10. Delete session state.

## Data Model

### `shopping/shops.json` (persistent, on Google Drive)

Defines store and section ordering. Products reference stores and sections by name.

```json
[
  {
    "name": "Lidl",
    "position": 0,
    "sections": [
      { "name": "Produce", "position": 0 },
      { "name": "Dairy",   "position": 1 }
    ]
  },
  {
    "name": "Aldi",
    "position": 1,
    "sections": [
      { "name": "Dairy", "position": 0 }
    ]
  }
]
```

### `shopping/config.json` (persistent, on Google Drive)

Product catalogs per stakeholder. `location.position` orders products within their section.

```json
{
  "always_buy": [
    { "name": "Bananas",      "default_quantity": 6, "location": { "store": "Lidl", "section": "Produce", "position": 0 } }
  ],
  "person_a": [
    { "name": "Whole Milk",   "default_quantity": 2, "location": { "store": "Lidl", "section": "Dairy",   "position": 0 } }
  ],
  "person_b": [
    { "name": "Greek Yogurt", "default_quantity": 1, "location": { "store": "Aldi", "section": "Dairy",   "position": 0 } }
  ]
}
```

Final list sort key: **shop.position → section.position → product.position** (all resolved via `shopping/shops.json`).

### `shopping/session.json` (temporary, deleted after completion)

```json
{
  "week": "2025-W24",
  "person_a": { "done": false, "items": [], "conversation": [] },
  "person_b": { "done": false, "items": [], "conversation": [] }
}
```

## Tech Stack

| Layer | Technology |
|---|---|
| Hosting | Google Cloud Functions / Cloud Run |
| Scheduler | Google Cloud Scheduler |
| AI | Gemini 2.5 Flash |
| Email | Gmail API |
| Storage | Google Drive API (JSON files) |
| Output | Google Docs API |
| Language | Python 3.13 |
| Validation | Pydantic v2 |

## Local Development

### Prerequisites

- Python 3.13 (managed via `pyenv` — version pinned in `.python-version`)
- [uv](https://github.com/astral-sh/uv) for package management
- A Google Cloud project with the following APIs enabled:
  - Gmail API
  - Google Drive API
  - Google Docs API
  - Vertex AI / Gemini API

### Setup

```bash
# Create venv and install deps
uv venv
source .venv/bin/activate
uv pip install -e ".[dev]"

# Copy and fill in environment variables
cp .env.example .env
# Edit .env with your credentials and file IDs

# Install pre-commit hooks
pre-commit install

# Run checks
pre-commit run --all-files
pytest
```

### Running a function locally

```bash
functions-framework --target=email_webhook --debug
```

## Design Principles

- Single active session only — previous state is deleted before starting a new one.
- No database — Google Drive JSON files are the sole source of truth.
- No user memory beyond the product catalog.
- LLM used only for conversational extraction; all workflow transitions are deterministic code.
- Stateless: every invocation loads → processes → saves → exits.
