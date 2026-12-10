# Rasad

**LLM resume tailoring fails in production when models invent numbers, skills, or experience IDs. Rasad enforces deterministic code-level guardrails and atomic state transitions before rendering PDFs or notifying the operator.**

Rasad is an asynchronous job-monitoring and bilingual (Persian/English) resume-tailoring agent built with Python 3.12, Playwright, `selectolax`, Pydantic v2, `aiosqlite`, Gemini REST API, and Chromium. It scrapes job postings, filters them with a Persian-aware rule engine, detects cross-platform duplicates, tailors a structured master resume with strict anti-hallucination validation, renders both clean ATS and highlighted review PDFs, and runs a two-way Telegram human-in-the-loop (HITL) approval workflow.

## Architecture

```mermaid
flowchart LR
    A["Playwright + selectolax<br/>(JobVision & Jobinja)"] --> B["Persian Rule Engine<br/>+ Cross-Platform Dedup"]
    B --> C["Atomic SQLite State<br/>(aiosqlite CAS)"]
    C --> D["Gemini Tailoring<br/>+ Code Guardrails & 1x Retry"]
    D --> E["Deterministic ChangeSet<br/>+ Dual Chromium PDFs (ATS / Review)"]
    E --> F["Two-Way Telegram Bot<br/>(HITL Approve / Regenerate / Skip)"]
```

## Status

| Phase | Scope | State |
| --- | --- | --- |
| 1 | Async scraping, Persian rule engine, SQLite state, Telegram notifications (Tasks 1-6) | Done |
| 2 | Cross-platform duplicate detection, Gemini tailoring + zero-hallucination guardrails, ChangeSet + dual PDF rendering, two-way Telegram HITL review bot (Tasks 7-10) | Done |
| 3 | Apply-flow probe script with redaction tests & automated board submission (Tasks 11-12) | In Progress (Task 11 part 1 committed) |

Task specifications live in [tasks/](tasks/) and the build contract is documented in [CLAUDE.md](CLAUDE.md).

## Key Engineering Decisions

- **Code-Level Zero-Hallucination Guardrail (`src/resume/tailor.py`):** Every `TailoringPlan` returned by the LLM is validated deterministically against the locked IDs of the master resume. The validator rejects unknown or misplaced IDs, duplicate IDs, empty summaries, wrong-language outputs, and any numeric token not present in the master resume (normalizing ASCII and Arabic thousands/decimal separators). Unseen technical terms raise warnings, and any validation errors or warnings trigger a single self-correction retry listing the exact violations before failing safely.
- **Deterministic ChangeSet & Dual Chromium PDFs (`src/resume/changes.py`, `src/resume/render.py`):** The LLM never reports its own edits. Diffs are computed in Python against the master resume to drive a highlighted **Review PDF** (with `<mark>` tags, warnings box, removed items list, and Jalali/Gregorian date formatting) alongside a clean single-column **ATS PDF** rendered offline via Chromium with embedded Vazirmatn fonts.
- **Atomic State Machine & Idempotent Bot (`src/database.py`, `src/bot/service.py`):** All job status transitions (`NEW -> NOTIFIED -> TAILORED -> APPROVED / SKIPPED`) use an atomic SQLite compare-and-set (`transition_status`) guarded by `can_transition` and schema-versioned migrations (`PRAGMA user_version` with automatic `{db_path}.bak-v{version}` backups). Double-taps in Telegram or daemon restarts cannot queue or bill a tailoring run twice.
- **Cross-Platform Deduplication (`src/duplicates.py`):** Transitive union-find groups probable duplicates across boards using normalized company keys, bilingual title token overlap, and a configurable time window, labeling groups without hiding postings.
- **Privacy-First Logging:** Prompts, tailoring plans, resume text, and cover letters are never written to logs; log lines emit only IDs, counts, and token usage.
- **Offline Test Suite (`tests/`):** 21 test modules covering 800+ offline `pytest` assertions across parsers, rule matching, duplicate clustering, state transitions, guardrail validation, PDF rendering, bot callbacks, and probe redaction without requiring network access or a live browser.

## Quick Start

Requires Python 3.11+ (3.12 recommended) and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run playwright install chromium
cp config/.env.example config/.env
```

Fill in `config/.env` (Telegram tokens, allowed user IDs, `GEMINI_API_KEY`, optional proxy settings) and configure your search profiles in `config/config.yaml` and master resume in `config/master_resume.yaml` (see `config/master_resume.example.yaml`).

First run (visible browser to pass Cloudflare and save session cookies to `data/browser_state/`):

```bash
uv run python main.py --once --headful
```

## CLI Modes & Verification

```bash
# Pipeline & bot modes
uv run python main.py --once                  # Run scrape -> filter -> notify once
uv run python main.py --daemon                # Run on schedule + Telegram review bot
uv run python main.py --bot                   # Run only the Telegram review bot
uv run python main.py --reevaluate --dry-run  # Preview profile changes without mutating DB
uv run python main.py --reevaluate --since-days 30

# Standalone resume tailoring & PDF rendering
uv run python -m src.resume.tailor --job <platform>:<external_id> [--save]
uv run python -m src.resume.render --resume-id N

# Offline test suite (no network, no API keys, no live browser needed)
uv run pytest
```

`--once` and `--reevaluate` exit codes: `0` success, `1` fatal config/DB error, `2` partial failure (platform or notification issue), `130` interrupted.

## Project Layout

```text
main.py                  CLI entry point (--once, --daemon, --bot, --reevaluate)
config/                  config.yaml, .env.example, master_resume.example.yaml
prompts/                 Jinja2 LLM system & user templates (tailor_system.md, tailor_user.md)
templates/               HTML/CSS templates for Chromium ATS & review PDFs
assets/fonts/            Embedded Vazirmatn fonts
scripts/                 probe.py (live capture) and apply_probe.py
src/
  models.py              Pydantic v2 settings, config models, JobPost, status state machine
  database.py            Async SQLite persistence, schema migrations, atomic CAS transitions
  rule_engine.py         Persian-aware keyword & location rule engine
  duplicates.py          Cross-platform union-find duplicate detection
  utils.py               Persian/English text normalization & human-like delays
  scrapers/              Async Playwright + selectolax scrapers (JobVision, Jobinja)
  notifier/              httpx Telegram channel notifier
  llm/                   LLM client abstraction & Gemini REST API adapter
  resume/                Master resume schema, tailoring guardrails, ChangeSet, Chromium PDF renderer
  bot/                   Two-way Telegram HITL review bot (callbacks, messages, worker queue)
tests/                   21 offline pytest modules (800+ tests)
```

## Data, Privacy & Limitations

- **Runtime data is gitignored:** `data/` (SQLite DB, rotating logs, browser state, debug captures), `config/.env`, and personal resume YAML files are excluded from version control.
- **Limitations:**
  - Scrapers currently target two Iranian job boards (JobVision and Jobinja), both sitting behind Cloudflare and requiring an initial `--headful` run to establish browser state.
  - Automated job-board form submission (Phase 3, Task 12) is not yet enabled; approved applications currently deliver the clean ATS PDF, cover letter, and job link to the operator's private Telegram review chat.
