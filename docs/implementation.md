# Implementation Guide: Daily GCC India News Digest Agent

| Field | Value |
|---|---|
| **Project** | Alpha (`kezense/alpha`) |
| **Source PRD** | [daily-news-agent-prd.md](./daily-news-agent-prd.md) (Task 002, Issue `#3`, PR `#6`) |
| **Target File** | `docs/implementation.md` |
| **Runtime** | Local Python 3.11+ on Windows, orchestrated with LangGraph |
| **Schedule** | Daily at **9:15 AM IST** (UTC+05:30) via Windows Task Scheduler (with run-on-wake) |
| **Status** | Ready for Review & Execution |
| **Owner / Maintainer** | `@ashwinberyl` |

---

## How to Use This Document

This guide breaks [daily-news-agent-prd.md](./daily-news-agent-prd.md) into **15 sequential, tightly connected implementation steps**. Executing them in order takes you from an empty repository (containing only `README.md` and `docs/`) to a tested, secured, scheduled, and PR-reviewed **Daily GCC India News Digest Agent**.

Every step uses the exact same four-part structure:
1. **Step Name** — Clear identifier and title.
2. **Description** — What the step accomplishes, plus its explicit connection to the previous and next steps.
3. **Step-by-Step Guidance** — Exact, minute instructions (paths, schemas, function signatures, edge cases, commands, and checks).
4. **Definition of Done** — Concrete, checkable criteria confirming the step is complete before advancing.

> **Alpha Workflow Reminder:** Per [README.md](../README.md), agents do the work while a human stays in the loop for every doubt and every risk. Work on a branch, never commit secrets, never commit directly to `main`, and require review + explicit human approval before merging. Do **not** modify Alpha's root `README.md` roadmap as part of building this standalone agent.

---

## End-to-End Implementation Flow

```mermaid
flowchart TD
    S1["Step 1: Branch, Layout & Python Env"] --> S2["Step 2: Git Hygiene, .env & Config Loader"]
    S2 --> S3["Step 3: Logging & LangGraph State Schema"]
    S3 --> S4["Step 4: RSS News Ingestion (Node 1)"]
    S4 --> S5["Step 5: URL Normalizer, Filter & JSON History (Node 2)"]
    S5 --> S6["Step 6: Top-5 Selection & Source Summary Extractor (Node 3)"]
    S6 --> S7["Step 7: HTML + Inline CSS Templates & Renderer (Node 4)"]
    S7 --> S8["Step 8: Gmail SMTP Delivery & Atomic Persist (Nodes 5 & 6)"]
    S8 --> S9["Step 9: Assemble LangGraph StateGraph"]
    S9 --> S10["Step 10: CLI Entry Point, Lockfile & Dry-Run Mode"]
    S10 --> S11["Step 11: Automated Unit & Integration Tests"]
    S11 --> S12["Step 12: Manual Dry Run & Live Smoke Test"]
    S12 --> S13["Step 13: Windows Runner & Task Scheduler (9:15 AM IST)"]
    S13 --> S14["Step 14: Security Review, Code Review & Usage Docs"]
    S14 --> S15["Step 15: Pull Request, Human Approval & First Run Check"]
```

---

## Target Project Layout

All steps below build toward this exact, self-contained layout inside the repository:

```text
alpha/
├── .gitignore
├── .env.example
├── .env                              # LOCAL ONLY (git-ignored, never committed)
├── README.md                         # Unchanged Alpha root README
├── requirements.txt                  # Runtime dependencies
├── requirements-dev.txt              # Test/dev dependencies
├── pyproject.toml                    # Package metadata & pytest config (src layout)
├── docs/
│   ├── daily-news-agent-prd.md       # Source PRD (Task 002)
│   ├── implementation.md             # This guide
│   └── agent-setup.md                # Added in Step 14 (operator runbook)
├── templates/
│   ├── template.html                 # Predefined outer email shell (PRD §7.2)
│   └── item_card.html                # Predefined repeating story card (PRD §7.3)
├── src/
│   └── gcc_news_agent/
│       ├── __init__.py
│       ├── __main__.py               # Supports `python -m gcc_news_agent`
│       ├── config.py                 # Env loading & validation
│       ├── logging_setup.py          # File + console logger with secret safety
│       ├── state.py                  # Shared LangGraph TypedDict state & models
│       ├── fetcher.py                # Node 1: ET GCC RSS fetcher
│       ├── history.py                # URL normalization, JSON load/atomic save, Node 6
│       ├── deduplicator.py           # India-GCC relevance check & Node 2
│       ├── selector.py               # Node 3: Top-5 selection & source summary cleanup
│       ├── renderer.py               # Node 4: Escaped HTML + plain-text renderer
│       ├── mailer.py                 # Node 5: Gmail SMTP delivery
│       ├── graph.py                  # LangGraph StateGraph wiring & routing
│       └── main.py                   # CLI entry point, lockfile, exit codes
├── scripts/
│   └── run_daily_digest.ps1          # Windows Task Scheduler wrapper script
├── data/
│   └── sent_history.json             # LOCAL RUNTIME STATE (git-ignored, retained indefinitely)
├── logs/
│   ├── agent.log                     # LOCAL RUNTIME LOG (git-ignored)
│   └── preview.html                  # Generated only by --dry-run (git-ignored)
└── tests/
    ├── conftest.py
    ├── fixtures/
    │   ├── et_gcc_sample.xml
    │   └── et_gcc_malformed.xml
    ├── test_config.py
    ├── test_fetcher.py
    ├── test_history_and_dedup.py
    ├── test_selector.py
    ├── test_renderer.py
    ├── test_mailer.py
    ├── test_graph_integration.py
    └── test_main.py
```

---

## Step 1: Set Up Branch, Project Layout, and Python Environment

### Description
Create a dedicated implementation branch, verify the local Python installation on Windows, scaffold the exact directory layout, and install pinned runtime and test dependencies inside an isolated virtual environment. This step establishes the clean workspace foundation without adding any application logic yet.

- **Previous Step:** Start of implementation (approved PRD at `docs/daily-news-agent-prd.md`).
- **Next Step:** Hands off the empty package scaffold and working `.venv` to **Step 2**, where Git hygiene, `.env`, and runtime configuration are added before writing any code that reads credentials or writes runtime state.

### Step-by-Step Guidance
1. **Confirm base branch and create a feature branch:**
   - Ensure `docs/daily-news-agent-prd.md` is present on your base branch (`main` after PR `#6` is merged; if starting prior to merge, branch off `docs/daily-news-agent-prd` and document the stacked PR base).
   - Run in PowerShell from `D:\GithubProjects\alpha`:
     ```powershell
     git fetch origin
     git checkout -b feat/daily-news-agent
     ```
2. **Verify Python version and timezone prerequisite:**
   - Run `python --version` and verify **Python 3.11 or newer** is installed (Python 3.11+ includes `zoneinfo` and modern typing support; ensure `tzdata` is included on Windows because Windows ships without IANA timezone data for `ZoneInfo("Asia/Kolkata")`).
3. **Create the directory skeleton:**
   - Create empty folders: `templates/`, `src/gcc_news_agent/`, `scripts/`, `data/`, `logs/`, `tests/fixtures/`.
   - Create empty package marker file `src/gcc_news_agent/__init__.py`. (No `tests/__init__.py` is needed with pytest's `pythonpath = ["src"]` configuration.)
   - Let runtime code create `data/` and `logs/` on demand via `mkdir(parents=True, exist_ok=True)` so Git stays clean and never tracks empty runtime folders or stray files.
4. **Create `pyproject.toml` using the `src` layout:**
   - Define project metadata (`name = "gcc-news-agent"`, `requires-python = ">=3.11"`), `[project.scripts]` entry `gcc-news-agent = "gcc_news_agent.main:main"`, `[tool.setuptools.packages.find]` pointing `where = ["src"]`, and `[tool.pytest.ini_options]` with `pythonpath = ["src"]` and `testpaths = ["tests"]`.
5. **Create `requirements.txt` and `requirements-dev.txt`:**
   - In `requirements.txt`, add the minimal runtime dependencies matching the PRD tech stack (no LLM SDKs, no database drivers, no web frameworks):
     - `langgraph>=0.2` (workflow orchestration; check compatibility with your installed Python version and pin the exact tested version after install)
     - `feedparser>=6.0,<7.0` (RSS parsing)
     - `requests>=2.31,<3.0` (HTTP fetching with explicit timeouts and retries)
     - `python-dotenv>=1.0,<2.0` (`.env` loading)
     - `tzdata>=2024.1` (reliable `Asia/Kolkata` timezone resolution on Windows)
   - In `requirements-dev.txt`, add:
     - `-r requirements.txt`
     - `pytest>=8.0,<9.0`
   - *(Pin exact tested versions with `pip freeze` after installing and verifying compatibility, or lock exact tested ranges so future installs are reproducible.)*
6. **Create and activate `.venv`, install dependencies, and install package in editable mode:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements-dev.txt
   pip install -e . --no-deps
   ```
   *(Installing editable now ensures `python -m gcc_news_agent` and `from gcc_news_agent...` imports work cleanly in every subsequent step without manual `PYTHONPATH` tweaks.)*
7. **Smoke-check imports in the virtual environment:**
   ```powershell
   python -c "import langgraph, feedparser, requests, dotenv, zoneinfo; print(zoneinfo.ZoneInfo('Asia/Kolkata'))"
   ```
   Confirm it prints `Asia/Kolkata` with exit code `0`.

### Definition of Done
- [ ] Active Git branch is `feat/daily-news-agent` (not `main`).
- [ ] Full directory structure (`src/gcc_news_agent/`, `templates/`, `scripts/`, `tests/fixtures/`) matches the target layout.
- [ ] `pyproject.toml`, `requirements.txt`, and `requirements-dev.txt` exist and contain **no** LLM, database, or cloud dependencies.
- [ ] `.venv` is created locally, all packages install cleanly, and the import smoke-check (including `ZoneInfo("Asia/Kolkata")`) exits `0`.
- [ ] Alpha's root `README.md` is untouched.

---

## Step 2: Configure Git Hygiene, Environment Variables, and Runtime Config Loader

### Description
Protect secrets and runtime artifacts with `.gitignore`, document every runtime setting in `.env.example`, prepare the local `.env` with a Gmail App Password, and build `src/gcc_news_agent/config.py` to load and strictly validate configuration at startup. This satisfies PRD FR-9 and guarantees fail-fast behavior if any required setting is missing or malformed.

- **Previous Step:** Uses the directory scaffold and `python-dotenv` / `tzdata` installed in **Step 1**.
- **Next Step:** Supplies the validated `Config` dataclass to **Step 3** (logging setup & initial LangGraph state) and every downstream runtime module.

### Step-by-Step Guidance
1. **Create `.gitignore` at the repository root before creating `.env`:**
   - Ignore at minimum:
     - `.env` and `.env.*` (with explicit negation `!.env.example`)
     - `.venv/`, `venv/`
     - `__pycache__/`, `*.py[cod]`, `*.egg-info/`, `.pytest_cache/`
     - `data/sent_history.json`, `data/*.tmp`, `data/*.corrupt*`
     - `logs/*.log`, `logs/*.log.*`, `logs/preview.html`, `logs/*.lock`
   - Run `git check-ignore -v .env data/sent_history.json logs/agent.log` after creating `.gitignore` to confirm Git ignores all three.
2. **Create `.env.example` with non-secret placeholders only:**
   - Include every key, inline comment, and safe default (do **not** put real passwords or real email addresses inside `.env.example`):
     ```ini
     # Gmail SMTP settings (use a 16-character Google App Password, NOT your normal password)
     SMTP_HOST=smtp.gmail.com
     SMTP_PORT=465
     SMTP_USE_SSL=true
     SMTP_TIMEOUT_SECONDS=30
     SMTP_USERNAME=your-sender@gmail.com
     SMTP_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx
     EMAIL_FROM=your-sender@gmail.com
     EMAIL_RECIPIENTS=recipient1@example.com,recipient2@example.com

     # RSS Feeds (ET GCC primary + secondary)
     PRIMARY_RSS_URL=https://gcc.economictimes.indiatimes.com/rss/topstories
     SECONDARY_RSS_URL=https://gcc.economictimes.indiatimes.com/rss/recentstories
     RSS_TIMEOUT_SECONDS=15
     RSS_MAX_RETRIES=2

     # Digest & Filter Settings
     MAX_STORIES=5
     MAX_SUMMARY_CHARS=360
     REQUIRE_INDIA_FILTER=true

     # Local Paths (relative paths resolve from repository root)
     HISTORY_FILE_PATH=data/sent_history.json
     LOG_FILE_PATH=logs/agent.log
     TEMPLATES_DIR=templates
     TIMEZONE=Asia/Kolkata

     # Email Template Branding (reusable placeholders from PRD Section 7)
     EMAIL_BRAND_NAME=ALPHA BRIEFING
     EMAIL_TITLE=Top GCC News in India
     EMAIL_INTRO_LINE=Today's curated digest of Global Capability Center news across India.
     EMAIL_FOOTER_NOTE=Automated daily briefing • Summaries sourced directly from the original publishers.
     ```
3. **Create your local `.env` (never commit it):**
   - Copy `.env.example` to `.env`.
   - In the sender Google Account: enable **2-Step Verification**, generate a dedicated **App Password** labeled `Alpha Daily News Agent`, and paste it into `SMTP_APP_PASSWORD` (no quotes needed; strip spaces if preferred, though Gmail accepts spaces).
   - Set `SMTP_USERNAME` and `EMAIL_FROM` to that sender Gmail address.
   - Set `EMAIL_RECIPIENTS` to the PRD-approved list: `ashwinberyl@gmail.com,gayathrikesavanatcloud@gmail.com` (never hardcode these addresses in Python source files!).
   - Verify `git status` does **not** list `.env`.
4. **Implement `src/gcc_news_agent/config.py`:**
   - Define a custom exception `ConfigError(ValueError)`.
   - Define an immutable `@dataclass(frozen=True) class Config:` holding all typed fields above (`smtp_port: int`, `smtp_use_ssl: bool`, `email_recipients: tuple[str, ...]`, `history_file_path: Path`, `log_file_path: Path`, `templates_dir: Path`, etc.).
   - Implement helper `_parse_bool(value: str, key: str) -> bool` (accepts `true/false/1/0/yes/no`, raises `ConfigError` otherwise).
   - Implement helper `_parse_int(value: str, key: str, *, min_value: int, max_value: int) -> int`.
   - Implement helper `_parse_recipients(raw: str) -> tuple[str, ...]`: split on `,`, strip whitespace, drop empty trailing commas, validate each entry contains `@` and `.` in the domain part and no whitespace/newlines (prevents SMTP header injection), deduplicate preserving order, require at least 1 recipient.
   - Implement helper `_validate_http_url(url: str, key: str) -> str`: confirm `http` or `https` scheme and non-empty `netloc` (secondary URL may be empty string `""` to disable secondary feed).
   - Implement `load_config(env_file: Path | None = None, *, base_dir: Path | None = None) -> Config`:
     - Resolve `base_dir` (default: repository root, computed via `Path(__file__).resolve().parents[2]`).
     - If `env_file` is explicitly passed and does not exist, raise `ConfigError`. Otherwise call `load_dotenv(dotenv_path=env_file or (base_dir / ".env"), override=False)` so OS environment variables can still override `.env` cleanly.
     - Collect **all** missing/invalid keys before raising a single descriptive `ConfigError` listing key names only (never print `SMTP_APP_PASSWORD` or secret values in error messages!).
     - Validate `SMTP_PORT` is in `1..65535` and `SMTP_TIMEOUT_SECONDS` is in `5..120`; raise `ConfigError` on mismatched standard Gmail combos (`smtp_use_ssl=True` with port `587`, or `smtp_use_ssl=False` with port `465`).
     - Validate `MAX_STORIES` is in `1..5` (default `5`) so PRD cap is respected.
     - Validate `TIMEZONE` loads via `ZoneInfo(timezone_str)`.
     - Resolve relative `HISTORY_FILE_PATH`, `LOG_FILE_PATH`, and `TEMPLATES_DIR` against `base_dir`.
   - Ensure `Config.__repr__` or a `safe_summary()` helper masks `smtp_app_password` as `"***"` so it can never be logged accidentally.

### Definition of Done
- [ ] `.gitignore` ignores `.env`, `.venv/`, `data/sent_history.json`, `logs/`, caches, and temp/lock files — confirmed with `git check-ignore -v`.
- [ ] `.env.example` documents every key with placeholder values only (no real emails or passwords).
- [ ] Local `.env` exists with working sender App Password and `EMAIL_RECIPIENTS` set, and is untracked in `git status`.
- [ ] `src/gcc_news_agent/config.py` loads, validates, and returns an immutable `Config` object with `smtp_app_password` masked in `repr`/summaries.
- [ ] Zero recipient emails or passwords appear anywhere in Python source code.

---

## Step 3: Implement Structured Logging and Shared LangGraph State Schema

### Description
Set up UTF-8-safe console + rotating file logging with secret redaction, and define the typed data structures and shared `DigestState` `TypedDict` that every LangGraph node will read and return. This creates the strict internal contract connecting all six pipeline nodes.

- **Previous Step:** Consumes `Config.log_file_path` and `Config.timezone` produced by **Step 2**.
- **Next Step:** Provides the logger factory and `DigestState` contract consumed directly by **Steps 4–9** (Nodes 1–6 and graph assembly).

### Step-by-Step Guidance
1. **Implement `src/gcc_news_agent/logging_setup.py`:**
   - Implement a custom `RedactingISTFormatter(logging.Formatter)` that:
     - Formats timestamps in `ZoneInfo(timezone_name)` as `YYYY-MM-DD HH:MM:SS IST | LEVEL | module | message`.
     - Overrides `format(self, record)` to call `super().format(record)` first and then replace any registered non-empty secret string (specifically `config.smtp_app_password`) with `"***REDACTED***"`. *(Redacting the final formatted string guarantees coverage across `record.msg`, `%`-formatted args, AND exception tracebacks — not just raw `record.msg`!)*
   - Implement `configure_logging(log_file_path: Path, timezone_name: str = "Asia/Kolkata", *, secrets: tuple[str, ...] = (), level: int = logging.INFO) -> logging.Logger`:
     - Ensure `log_file_path.parent.mkdir(parents=True, exist_ok=True)`.
     - Use a dedicated logger name (`"gcc_news_agent"`), clear duplicate handlers only if reconfigured in tests, and set `logger.propagate = False`.
     - Attach a `RotatingFileHandler` (`encoding="utf-8"`, `maxBytes=2_000_000`, `backupCount=5`) so logs stay bounded over years of daily runs.
     - Attach a `StreamHandler(sys.stdout)` so manual CLI runs and Task Scheduler debugging display progress immediately.
     - Attach the `RedactingISTFormatter` instance to both handlers.
2. **Implement `src/gcc_news_agent/state.py`:**
   - Define immutable record types (use `TypedDict` or `@dataclass(frozen=True)` consistently; plain `dict`/`TypedDict` serializes effortlessly in LangGraph state):
     - `StoryCandidate(TypedDict)`:
       - `title: str`
       - `url: str` (raw URL from feed)
       - `normalized_url: str` (populated in Step 5)
       - `raw_summary: str` (uncleaned `<description>` or summary text from feed)
       - `published_at: str | None` (ISO 8601 UTC string when parseable, else `None`)
       - `source_name: str` (e.g., `"ET GCC"`)
       - `feed_url: str`
     - `SelectedStory(TypedDict)`:
       - `index: int` (1-based display index: `1..5`)
       - `title: str`
       - `url: str` (validated `http://` or `https://` original URL)
       - `normalized_url: str`
       - `summary: str` (cleaned source summary, plain text, no HTML, no LLM)
       - `published_at: str | None`
       - `item_meta: str` (formatted display metadata, e.g., `"02 Jan 2027 • ET GCC"`)
     - `HistoryRecord(TypedDict)`:
       - `normalized_url: str`
       - `url: str`
       - `title: str`
       - `published_at: str | None`
       - `sent_at: str` (ISO 8601 timestamp in IST)
     - `DigestState(TypedDict)`:
       - `run_id: str` (e.g., `20270102-091500` IST)
       - `started_at: str` (ISO 8601 IST timestamp)
       - `dry_run: bool`
       - `raw_candidates: list[StoryCandidate]`
       - `history_records: list[HistoryRecord]`
       - `seen_urls: set[str]`
       - `unseen_stories: list[StoryCandidate]`
       - `selected_stories: list[SelectedStory]`
       - `email_subject: str`
       - `email_html: str`
       - `email_text: str`
       - `email_sent: bool`
       - `history_persisted: bool`
       - `status: str` (explicit literals: `"initialized"`, `"fetched"`, `"deduplicated"`, `"skipped_no_unseen"`, `"selected"`, `"skipped_no_valid_stories"`, `"rendered"`, `"dry_run_complete"`, `"sent"`, `"send_failed"`, `"completed"`, `"failed"`)
       - `error: str | None`
   - Implement `create_initial_state(*, timezone_name: str, dry_run: bool = False) -> DigestState` that populates defaults cleanly (empty lists/sets, `email_sent=False`, `history_persisted=False`, `status="initialized"`, `error=None`). *(Because the graph runs locally in-memory without a checkpointer, `set[str]` for `seen_urls` is fast and idiomatic.)*
   - Add a `RunStatus` helper (e.g., `Literal` type alias) so typos in status strings are caught during review and tests.

### Definition of Done
- [ ] `src/gcc_news_agent/logging_setup.py` writes UTF-8 IST-timestamped logs to both console and rotating file, and redacts the SMTP password if passed through a log message.
- [ ] `src/gcc_news_agent/state.py` defines `StoryCandidate`, `SelectedStory`, `HistoryRecord`, `DigestState`, and `create_initial_state()`.
- [ ] Every field required by PRD Nodes 1–6 is represented cleanly in `DigestState`.
- [ ] Running a quick `python -c "from gcc_news_agent.state import create_initial_state; print(create_initial_state(timezone_name='Asia/Kolkata'))"` succeeds.

---

## Step 4: Build RSS News Ingestion Module (Node 1 — `fetch_news`)

### Description
Implement Node 1 to fetch GCC-in-India candidate stories from the official **ET GCC RSS** feeds (`topstories` primary, `recentstories` secondary) using `requests` with timeouts/retries and `feedparser` for XML parsing. This satisfies PRD FR-3 (ingestion side) and the RSS timeout/failure handling in PRD §9.2.

- **Previous Step:** Writes parsed `StoryCandidate` dictionaries into `DigestState["raw_candidates"]` defined in **Step 3**, using URL/timeout/retry settings from **Step 2**.
- **Next Step:** Passes `raw_candidates` to **Step 5** (`load_history_and_deduplicate`), where URLs are normalized, checked for India-GCC relevance, and deduplicated against JSON history.

### Step-by-Step Guidance
1. **Implement `src/gcc_news_agent/fetcher.py`:**
   - Define `FetchError(RuntimeError)`.
   - Define a polite `User-Agent` header (e.g., `"AlphaGCCNewsDigest/1.0 (+local-personal-digest)"`).
   - Implement `fetch_feed_bytes(url: str, *, timeout_seconds: int, max_retries: int, session: requests.Session | None = None) -> bytes`:
     - Use `requests.get(url, headers=..., timeout=(5, timeout_seconds))` (explicit connect + read timeout; TLS verification stays enabled — never use `verify=False`).
     - Retry up to `max_retries` times with short exponential backoff (`1s`, `2s`) **only** on transient errors (`requests.Timeout`, `requests.ConnectionError`, HTTP `429`, `500`, `502`, `503`, `504`).
     - Do **not** retry on permanent `4xx` responses (e.g., `404`, `403`, `401`).
     - Raise `FetchError` with clear context (URL and HTTP status/error type) after exhausting retries.
2. **Parse feed entries safely with `feedparser`:**
   - Implement `_parse_published_iso(entry: Any) -> str | None`:
     - Inspect `entry.get("published_parsed")` or `entry.get("updated_parsed")`.
     - If present as a `time.struct_time`, convert via `calendar.timegm(parsed)` to UTC ISO 8601 (`datetime.fromtimestamp(ts, tz=timezone.utc).isoformat()`).
     - Return `None` gracefully if absent or unparseable (never crash on missing dates).
   - Implement `_extract_raw_summary(entry: Any) -> str`:
     - Prefer `entry.get("summary")` or `entry.get("description")`.
     - If absent, check `entry.get("content")` list (`item.get("value")`) as a secondary source-provided snippet.
     - Keep cleaning minimal here (just strip outer whitespace); full HTML stripping & length capping belong in **Step 6** so concerns stay cleanly separated.
   - Implement `parse_rss_feed(raw_xml: bytes, *, feed_url: str, source_name: str = "ET GCC") -> list[StoryCandidate]`:
     - Parse with `feedparser.parse(raw_xml)` (note: passing `bytes` from `requests` guarantees we control timeout, retries, and TLS — never pass the raw URL directly to `feedparser.parse(url)` because `feedparser` lacks strict timeout control!).
     - If `feed.bozo` is true, log a warning with `feed.bozo_exception`; continue only if `feed.entries` is non-empty, otherwise raise `FetchError` indicating malformed XML.
     - For each entry, extract `title`, `link`, `raw_summary`, `published_at`, and store the exact `feed_url` (so **Step 6** can distinguish primary `topstories` ordering from secondary `recentstories` ordering). Skip entries missing both `title` and `link`.
3. **Combine primary and secondary ET GCC feeds cleanly:**
   - Implement `fetch_all_candidates(config: Config, *, session: requests.Session | None = None) -> list[StoryCandidate]`:
     - Fetch `config.primary_rss_url` first so top stories lead ordering.
     - If `config.secondary_rss_url` is configured, fetch it too and **append** its candidates after primary candidates (this provides fallback coverage if `topstories` has fewer than 5 unseen stories or fails transiently!).
     - Failure policy:
       - If primary fails **and** secondary succeeds → log a warning and continue with secondary candidates.
       - If **both** fail (or primary fails and no secondary is configured) → raise `FetchError`.
       - If fetch succeeds with `0` entries total → return `[]` with `status="fetched"` so Node 2 routes cleanly to `skipped_no_unseen` (no email, JSON unchanged).
     - *(Optional note from PRD §6.1: keep Google News RSS out of default runtime so we stay minimal and avoid redirect-URL wrapping. If ever added later, it fits cleanly as a third optional URL setting without changing downstream nodes.)*
4. **Expose the LangGraph node factory `make_fetch_news_node(config: Config)`:**
   - Returns `fetch_news_node(state: DigestState) -> dict[str, Any]`.
   - Calls `fetch_all_candidates(config)`, logs count per feed and total fetched.
   - On success, returns `{"raw_candidates": candidates, "status": "fetched", "error": None}`.
   - On `FetchError` or unexpected exception, logs full error context and returns `{"raw_candidates": [], "status": "failed", "error": str(exc)}` so the graph exits cleanly without sending an email or modifying history.

### Definition of Done
- [ ] `src/gcc_news_agent/fetcher.py` fetches RSS over HTTPS via `requests` with explicit connect/read timeouts, TLS verification enabled, and bounded retries on transient failures.
- [ ] `feedparser` parses raw response `bytes` (not direct URL) and handles `bozo` feeds and missing dates gracefully.
- [ ] Primary feed (`topstories`) items appear ahead of secondary feed (`recentstories`) items; secondary feed acts as both supplement and fallback.
- [ ] `make_fetch_news_node(config)` returns partial state updates conforming strictly to `DigestState` and sets `status="failed"` on total fetch failure.

---

## Step 5: Build URL Normalizer, India-GCC Filter, and JSON History Store (Node 2 — `load_history_and_deduplicate`)

### Description
Implement URL normalization, local JSON history loading with missing-file and corrupt-file safety, atomic JSON write helpers (reused by Node 6 in Step 8), a lightweight India-GCC relevance check, and Node 2 deduplication (both cross-run and intra-run). This satisfies PRD FR-5, FR-6 (zero-unseen branching), and the deduplication/JSON reliability requirements in PRD §9.2.

- **Previous Step:** Consumes `raw_candidates` returned by **Step 4** (`fetch_news`).
- **Next Step:** Produces `history_records`, `seen_urls`, and `unseen_stories` for **Step 6** (`select_and_extract_summaries`), or routes directly to graceful exit when 0 unseen stories exist. Also provides `save_history_atomic()` to **Step 8** (Node 6).

### Step-by-Step Guidance
1. **Implement URL normalization and JSON storage in `src/gcc_news_agent/history.py`:**
   - Define `HistoryError(RuntimeError)`.
   - Implement `normalize_url(raw_url: str) -> str`:
     - Strip surrounding whitespace; if empty, return `""`.
     - Parse via `urllib.parse.urlsplit`.
     - Lowercase `scheme` and `hostname`.
     - Drop default ports (`:80` for `http`, `:443` for `https`); preserve non-default ports.
     - Drop `fragment` (`#section`).
     - Filter query parameters: drop known tracking keys (case-insensitive) such as `utm_*`, `fbclid`, `gclid`, `mc_cid`, `mc_eid`, `ref`, `ref_src`, `cmpid`, `si`, and `wt.*`; keep substantive query params (including short generic keys like `s` or `from` that could identify content on some sites) sorted alphabetically.
     - Normalize path: strip trailing `/` unless path is `"/"`.
     - Reassemble with `urlunsplit`.
   - Define the on-disk JSON schema (human-readable, retained indefinitely):
     ```json
     {
       "version": 1,
       "stories": [
         {
           "normalized_url": "https://gcc.economictimes.indiatimes.com/news/example",
           "url": "https://gcc.economictimes.indiatimes.com/news/example",
           "title": "Example headline",
           "published_at": "2027-01-02T03:00:00+00:00",
           "sent_at": "2027-01-02T09:15:12+05:30"
         }
       ]
     }
     ```
   - Implement `load_history(history_path: Path) -> list[HistoryRecord]`:
     - If `not history_path.exists()`: log `"No history file found at ...; initializing empty history (first run)."` and return `[]`.
     - Read UTF-8 JSON and validate: root is a `dict`, `"stories"` is a `list` of dicts containing string `"normalized_url"`.
     - **Corrupt JSON handling (PRD §9.2):** Do **not** silently overwrite corrupt history with `[]` (that would resend every historical story!). Instead, raise `HistoryError` explaining the parse failure and exact file path so the operator can inspect/restore it (and include a helper note in the error message to move the corrupt file aside only after review).
     - Return the validated list of `HistoryRecord` entries.
   - Implement `save_history_atomic(history_path: Path, records: list[HistoryRecord]) -> None`:
     - Ensure `history_path.parent.mkdir(parents=True, exist_ok=True)`.
     - Serialize payload `{"version": 1, "stories": records}` with `json.dumps(..., indent=2, ensure_ascii=False) + "\n"`.
     - Create temp file in the **same directory** (`tempfile.NamedTemporaryFile(mode="w", encoding="utf-8", dir=history_path.parent, prefix=".sent_history_", suffix=".tmp", delete=False)`).
     - Write serialized JSON, call `f.flush()`, call `os.fsync(f.fileno())`, close file.
     - Atomically replace target via `os.replace(tmp_path, history_path)`.
     - In an `except` block, remove `tmp_path` if it still exists before re-raising.
     - *(Retention rule per PRD §12 #7: never prune or expire entries; retain indefinitely.)*
2. **Implement India-GCC filter and Node 2 in `src/gcc_news_agent/deduplicator.py`:**
   - Implement `is_gcc_india_story(candidate: StoryCandidate) -> bool`:
     - Combine lowercase `title` + `raw_summary`.
     - Check for **India signal**: `"india"`, `"indian"`, or major Indian GCC hub cities/states (e.g., `"bengaluru"`, `"bangalore"`, `"hyderabad"`, `"chennai"`, `"pune"`, `"mumbai"`, `"noida"`, `"gurugram"`, `"gurgaon"`, `"delhi"`, `"ncr"`, `"kochi"`, `"coimbatore"`, `"kolkata"`, `"ahmedabad"`, `"thiruvananthapuram"`, `"trivandrum"`, `"chandigarh"`, `"jaipur"`, `"indore"`, `"karnataka"`, `"telangana"`, `"tamil nadu"`, `"maharashtra"`, `"uttar pradesh"`, `"haryana"`, `"gujarat"`, `"kerala"`). Use word-boundary regexes (`\b...\b`) so short tokens like `"ncr"` or `"it"` never false-match unrelated substrings.
     - Also note: for items coming directly from `gcc.economictimes.indiatimes.com` (ET's dedicated India GCC vertical), verify a GCC signal (`"gcc"`, `"gccs"`, `"global capability"`, `"capability cent"`, `"captive cent"`, `"gbs"`, `"global business services"`, `"innovation cent"`, `"r&d cent"`, `"delivery cent"`, `"engineering cent"`, `"tech cent"`, `"talent hub"`) **or** accept ET GCC feed items that carry an India signal — specifically avoid dropping valid ET GCC India stories whose headline uses a company expansion phrase without repeating "GCC".
     - Document the exact filter heuristic clearly so it can be tuned easily after inspecting live dry-run output in Step 12.
     - Controlled by `config.require_india_filter` (defaults `True`).
   - Implement `deduplicate_candidates(candidates, seen_urls, *, require_india_filter: bool) -> list[StoryCandidate]`:
     - Maintain a local `run_seen: set[str] = set()`.
     - For each candidate:
       - Compute `norm_url = normalize_url(candidate["url"])`. Skip if empty.
       - Skip if `norm_url in seen_urls` (already emailed in a previous run).
       - Skip if `norm_url in run_seen` (duplicate across primary & secondary feeds in the same run).
       - If `require_india_filter` and `not is_gcc_india_story(candidate)`: log skipped title at `INFO` level (so Step 12 dry-run inspection catches any false drops immediately) and continue.
       - Copy candidate with `"normalized_url": norm_url`, add `norm_url` to `run_seen`, append to `unseen`.
     - Return `unseen`.
   - Expose `make_deduplicate_node(config: Config)` returning `load_history_and_deduplicate_node(state: DigestState)`:
     - Calls `load_history(config.history_file_path)`. On `HistoryError`, log error and return `{"status": "failed", "error": str(exc)}`.
     - Builds `seen_urls = {rec["normalized_url"] for rec in records}`.
     - Calls `deduplicate_candidates(...)`.
     - Logs: `loaded history count`, `raw candidates`, `unseen after dedup/filter`.
     - If `len(unseen) == 0`, return `{"history_records": records, "seen_urls": seen_urls, "unseen_stories": [], "status": "skipped_no_unseen", "error": None}`.
     - Otherwise return `{"history_records": records, "seen_urls": seen_urls, "unseen_stories": unseen, "status": "deduplicated", "error": None}`.
   - Expose routing helper `route_after_deduplication(state: DigestState) -> Literal["select", "skip", "fail"]`:
     - `"fail"` if `state["status"] == "failed"` or `state["error"]` is set.
     - `"skip"` if `not state["unseen_stories"]` (0 unseen stories).
     - `"select"` otherwise.

### Definition of Done
- [ ] `normalize_url()` handles whitespace, scheme/host casing, default ports, fragments, tracking params, and trailing slashes consistently.
- [ ] `load_history()` returns `[]` on first run (missing file) and fails loudly without overwriting on corrupt JSON.
- [ ] `save_history_atomic()` writes to a same-directory temp file, flushes + `fsync`s, and replaces atomically with `os.replace()`.
- [ ] Cross-run duplicates (already in JSON) and intra-run duplicates (present in both ET GCC feeds) are both removed.
- [ ] `is_gcc_india_story()` uses word-boundary matching and keeps India GCC hub stories cleanly.
- [ ] `route_after_deduplication()` cleanly branches between `"select"`, `"skip"` (0 unseen), and `"fail"`.

---

## Step 6: Build Top-5 Selection and Direct Source Summary Extractor (Node 3 — `select_and_extract_summaries`)

### Description
Implement Node 3 to select up to the top 5 unseen stories (sending only 1–4 when fewer exist), validate each source URL, extract and clean each story's short summary directly from the RSS feed/website metadata (strictly **no LLM**), and format IST metadata strings for email display. This fulfills PRD FR-3, FR-4, FR-6, and the malformed-content safeguard in PRD §9.2.

- **Previous Step:** Consumes `unseen_stories` from **Step 5** (only invoked when at least 1 unseen story exists).
- **Next Step:** Hands 1–5 clean, validated `SelectedStory` items to **Step 7** (`render_email`), or skips sending cleanly if validation eliminates every candidate.

### Step-by-Step Guidance
1. **Implement `src/gcc_news_agent/selector.py`:**
   - **Strict URL validation:** `is_safe_http_url(url: str) -> bool`
     - Parse with `urllib.parse.urlsplit`.
     - Require `scheme.lower() in {"http", "https"}` and non-empty `netloc` and no control characters (`\r`, `\n`, `\t`, spaces inside scheme/host).
     - Rejects `javascript:`, `data:`, `file:`, relative paths, and blank URLs.
   - **HTML stripping without external heavy dependencies:**
     - Create a small subclass `_TextExtractor(HTMLParser)` from stdlib `html.parser`:
       - Skip text inside `<script>` and `<style>` tags.
       - Insert a space on block/break tags (`p`, `br`, `div`, `li`) so adjacent sentences don't mash together.
       - Collect text data into a list.
     - Implement `clean_source_summary(raw_summary: str, *, max_chars: int) -> str`:
       - If double-escaped HTML tags are detected (`re.search(r"&lt;/?[a-zA-Z]", raw_summary)`), run `html.unescape(raw_summary)` first so encoded tags like `&lt;p&gt;` get stripped; otherwise pass `raw_summary` directly into `_TextExtractor` (this avoids turning literal text like `"margin &lt; 5%"` into a broken HTML tag start that swallows trailing text!).
       - Run `html.unescape()` on the extracted text to decode entities (`&amp;`, `&rsquo;`, `&nbsp;`).
       - Collapse repeated whitespace (`" ".join(text.split())`).
       - Trim common RSS trailing markers (e.g., lone trailing `...` or `Read more` junk only if cleanly matched).
       - If length exceeds `max_chars`, truncate at the last word boundary `<= max_chars - 1` and append `"…"`.
       - **Zero LLM calls, zero fabricated text.**
   - **Title cleaning:**
     - Strip stray HTML tags/entities and collapse whitespace in `title` using the same helper (without adding an ellipsis unless genuinely longer than e.g. 240 chars).
   - **Display metadata formatting:**
     - Implement `format_item_meta(published_at_iso: str | None, source_name: str, timezone_name: str) -> str`:
       - If `published_at_iso` parses cleanly, convert to `ZoneInfo(timezone_name)` and format as `DD Mon YYYY` (e.g., `"02 Jan 2027 • ET GCC"`).
       - If `None` or unparseable, fall back to `source_name` (e.g., `"ET GCC"`).
2. **Selection ordering and cardinality rules:**
   - Partition by `candidate["feed_url"] == config.primary_rss_url`: keep primary `topstories` items first in their original feed order (honoring *The Economic Times*' own "top stories" ranking), followed by secondary `recentstories` items sorted newest-first (`published_at` descending, `None` last).
   - Iterate through ordered unseen candidates **until `len(selected) == config.max_stories` (default 5)** (this way, if candidate #2 fails URL validation or has an empty title, candidate #6 can fill the slot rather than dropping you to 4!):
     - Validate `is_safe_http_url(candidate["url"])`; skip and log warning if invalid.
     - Clean `title`; skip and log warning if empty.
     - Clean `summary = clean_source_summary(candidate["raw_summary"], max_chars=config.max_summary_chars)`.
     - If `summary` is empty, use the exact factual, non-fabricated fallback: `"Summary unavailable in the feed — read the original article at the source link."` (so a valid ET GCC headline is never silently dropped when the feed omits `<description>`).
     - Append `SelectedStory` with 1-based `index = len(selected) + 1`.
   - Note PRD FR-6 behavior:
     - 5+ valid unseen → sends exactly 5.
     - 1–4 valid unseen → sends only the 1–4 available.
     - 0 valid unseen → sets `status = "skipped_no_valid_stories"` so Node 4 does not render an empty email.
3. **Expose node factory and router:**
   - `make_select_node(config: Config)` returning `select_and_extract_node(state: DigestState)`.
   - `route_after_selection(state: DigestState) -> Literal["render", "skip", "fail"]`.

### Definition of Done
- [ ] `src/gcc_news_agent/selector.py` strips HTML tags/entities cleanly using stdlib `html.parser`, collapses whitespace, and truncates on word boundaries without calling any LLM.
- [ ] `is_safe_http_url()` rejects `javascript:`, `data:`, relative URLs, and malformed control characters.
- [ ] Selection returns up to `config.max_stories` (5) valid stories, preserves 1–4 available stories cleanly, and sets `status="skipped_no_valid_stories"` if 0 remain.
- [ ] `item_meta` formats publish dates in IST (`Asia/Kolkata`) with graceful fallback when absent.

---

## Step 7: Create Reusable HTML + Inline CSS Email Templates and Renderer (Node 4 — `render_email`)

### Description
Create the exact reusable HTML + inline CSS email templates specified in PRD §7 (`templates/template.html` and `templates/item_card.html`) and implement Node 4 to safely escape all dynamic fields, substitute every placeholder, produce a matching plain-text fallback, and build the email subject line.

- **Previous Step:** Consumes the 1–5 validated `SelectedStory` entries from **Step 6**.
- **Next Step:** Hands `email_subject`, `email_html`, and `email_text` to **Step 8** (`send_email`) — or to **Step 10**'s `--dry-run` preview writer.

### Step-by-Step Guidance
1. **Create `templates/template.html`:**
   - Copy the exact outer shell HTML + inline CSS markup from **PRD Section 7.2** ([daily-news-agent-prd.md](./daily-news-agent-prd.md#72-outer-email-shell-template-templatehtml)).
   - Verify it keeps **all 6 generic placeholders** intact and spelled identically:
     - `{{BRAND_NAME}}`
     - `{{EMAIL_TITLE}}`
     - `{{EDITION_META}}`
     - `{{INTRO_LINE}}`
     - `{{ITEMS_HTML}}`
     - `{{FOOTER_NOTE}}`
   - Do **not** move CSS into a `<style>` tag — keep all styles inline and layout table-based for uniform rendering in Gmail (web & mobile) and Outlook.
2. **Create `templates/item_card.html`:**
   - Copy the exact repeating card HTML + inline CSS markup from **PRD Section 7.3** ([daily-news-agent-prd.md](./daily-news-agent-prd.md#73-repeating-item-card-snippet-item_cardhtml)).
   - Verify it keeps **all 5 placeholders** intact:
     - `{{ITEM_INDEX}}`
     - `{{ITEM_META}}`
     - `{{ITEM_URL}}` (used in both headline link and "Read original article →" link)
     - `{{ITEM_TITLE}}`
     - `{{ITEM_SUMMARY}}`
3. **Implement `src/gcc_news_agent/renderer.py`:**
   - Define `RenderError(RuntimeError)`.
   - Define a generic `@dataclass(frozen=True) class EmailTemplateContext:` (`brand_name`, `email_title`, `edition_meta`, `intro_line`, `footer_note`) so the template renderer stays **fully reusable** for any future Alpha digest or report — zero GCC-specific logic inside the renderer!
   - Import `is_safe_http_url` from `gcc_news_agent.selector` for defense-in-depth URL validation inside the renderer.
   - Define `KNOWN_PLACEHOLDERS` containing the exact 11 template tokens (`{{BRAND_NAME}}`, `{{EMAIL_TITLE}}`, `{{EDITION_META}}`, `{{INTRO_LINE}}`, `{{ITEMS_HTML}}`, `{{FOOTER_NOTE}}`, `{{ITEM_INDEX}}`, `{{ITEM_META}}`, `{{ITEM_URL}}`, `{{ITEM_TITLE}}`, `{{ITEM_SUMMARY}}`).
   - Implement `render_digest_email(context: EmailTemplateContext, items: list[SelectedStory], templates_dir: Path) -> tuple[str, str]`:
     - Validate `items` is non-empty (raise `RenderError` otherwise — never render an empty digest).
     - Read `template.html` and `item_card.html` as UTF-8. Raise `RenderError` if either file is missing.
     - For each item in `items`:
       - Re-verify `is_safe_http_url(item["url"])` and raise `RenderError` on unsafe URLs.
       - Escape every field with `html.escape(str(value), quote=True)`:
         - `ITEM_INDEX`, `ITEM_META`, `ITEM_URL`, `ITEM_TITLE`, `ITEM_SUMMARY`.
       - Replace card placeholders in a **single pass** using `re.sub` with a lookup dictionary.
     - Join all rendered cards with `"\n"` to produce `items_html`.
     - Escape `brand_name`, `email_title`, `edition_meta`, `intro_line`, and `footer_note` with `html.escape(..., quote=True)`.
     - Replace outer-shell placeholders in a **single pass** using `re.sub` (`items_html` is inserted **raw** because it is already constructed from escaped values + trusted template markup). Single-pass substitution guarantees a story summary containing literal text like `{{FOOTER_NOTE}}` cannot be double-substituted.
     - Verify **none of the tokens in `KNOWN_PLACEHOLDERS`** remain anywhere in the final HTML (if any remain, raise `RenderError`). Checking `KNOWN_PLACEHOLDERS` avoids false failures if a real article quotes unrelated `{{DOUBLE_BRACE}}` text while still guaranteeing zero unreplaced template tokens.
     - Build a clean plain-text fallback (`email_text`) containing header, edition meta, numbered title + summary + URL per story, and footer note.
     - Return `(final_html, email_text)`.
   - Implement `build_subject(title: str, now_ist: datetime) -> str`:
     - Example: `"Top GCC News in India — 02 Jan 2027"`.
     - Strip any `\r` or `\n` characters to prevent SMTP header injection.
   - Implement `format_edition_meta(now_ist: datetime) -> str`:
     - Example: `"02 Jan 2027 • 9:15 AM IST"` (or actual run time like `"02 Jan 2027 • 09:15 AM IST"` — using actual IST run time makes catch-up/run-on-wake runs transparent!).
4. **Expose `make_render_node(config: Config)`:**
   - Returns `render_email_node(state: DigestState)` populating `email_subject`, `email_html`, `email_text`, and `status="rendered"`.
   - On `RenderError`, logs and returns `{"status": "failed", "error": str(exc)}`.

### Definition of Done
- [ ] `templates/template.html` and `templates/item_card.html` match PRD §7.2 and §7.3 with all inline CSS and table-based layout intact.
- [ ] Renderer uses single-pass placeholder substitution (no double-substitution bugs) and rejects any leftover `{{PLACEHOLDER}}` tokens.
- [ ] Every dynamic value is escaped with `html.escape(..., quote=True)`, and every `ITEM_URL` is re-validated to start with `http://` or `https://`.
- [ ] Subject line strips CR/LF characters, and a clean plain-text fallback is produced alongside HTML.
- [ ] `render_digest_email()` accepts generic `EmailTemplateContext` so it can be reused for non-GCC digests without code changes.

---

## Step 8: Implement Gmail SMTP Delivery and Post-Send Persistence Nodes (Nodes 5 & 6)

### Description
Implement Node 5 to deliver the rendered MIME email via Gmail SMTP over encrypted SSL/TLS using credentials from `Config`, and implement Node 6 to persist sent stories to the local JSON file **strictly after** delivery succeeds. This enforces the PRD's core reliability invariant: failed sends never mark stories as sent.

- **Previous Step:** Consumes `email_subject`, `email_html`, and `email_text` from **Step 7**, and reuses `save_history_atomic()` from **Step 5**.
- **Next Step:** Hands all completed node factories and routing predicates to **Step 9** for LangGraph `StateGraph` assembly.

### Step-by-Step Guidance
1. **Implement `src/gcc_news_agent/mailer.py` (Node 5):**
   - Define `MailDeliveryError(RuntimeError)`.
   - Implement `build_mime_message(*, sender: str, recipients: tuple[str, ...], subject: str, html_body: str, text_body: str) -> EmailMessage` (using Python's modern stdlib `email.message.EmailMessage`, which supersedes legacy `email.mime.multipart.MIMEMultipart` for cleaner UTF-8 handling):
     - Set `msg["From"] = sender`, `msg["To"] = ", ".join(recipients)`, `msg["Subject"] = subject.replace("\r", " ").replace("\n", " ")`.
     - Set `msg["Date"] = email.utils.formatdate(localtime=True)` and `msg["Message-ID"] = email.utils.make_msgid()`.
     - Call `msg.set_content(text_body, subtype="plain", charset="utf-8")`.
     - Call `msg.add_alternative(html_body, subtype="html", charset="utf-8")`.
   - Implement `send_email_smtp(config: Config, msg: EmailMessage) -> None`:
     - Build a verified TLS context: `ssl_context = ssl.create_default_context()` (never disable certificate verification).
     - Pass `timeout=config.smtp_timeout_seconds` explicitly to `SMTP_SSL` / `SMTP`.
     - Branch cleanly on `config.smtp_use_ssl`:
       - If `True` (default port `465`): `with smtplib.SMTP_SSL(config.smtp_host, config.smtp_port, timeout=config.smtp_timeout_seconds, context=ssl_context) as server:` → `server.login(config.smtp_username, config.smtp_app_password)` → `refused = server.send_message(msg, from_addr=config.email_from, to_addrs=list(config.email_recipients))`.
       - If `False` (e.g., port `587` STARTTLS): `with smtplib.SMTP(config.smtp_host, config.smtp_port, timeout=config.smtp_timeout_seconds) as server:` → `server.ehlo()` → `server.starttls(context=ssl_context)` → `server.ehlo()` → `server.login(...)` → `refused = server.send_message(...)`.
     - Catch `smtplib.SMTPAuthenticationError` with a clear actionable message (`"Gmail SMTP authentication failed. Verify SMTP_USERNAME and 16-character SMTP_APP_PASSWORD in .env."` — never print the password!).
     - Catch `smtplib.SMTPRecipientsRefused`, `smtplib.SMTPException`, `OSError` / `TimeoutError` and raise `MailDeliveryError` with sanitized context.
     - If `refused` is non-empty, raise `MailDeliveryError` listing the refused recipient(s) (and explicitly noting which recipients accepted delivery, if any, so operators know before retrying).
   - Expose `make_send_email_node(config: Config)`:
     - Returns `send_email_node(state: DigestState)`.
     - If `state["dry_run"]` is `True`: do **not** connect to SMTP! Log `"Dry run enabled; skipping SMTP delivery."` and return `{"email_sent": False, "status": "dry_run_complete", "error": None}`.
     - Otherwise build MIME message, call `send_email_smtp(...)`, log recipient count and message subject on success, return `{"email_sent": True, "status": "sent", "error": None}`.
     - On `MailDeliveryError` or unexpected error, log error and return `{"email_sent": False, "status": "send_failed", "error": str(exc)}`.
   - Expose `route_after_send(state: DigestState) -> Literal["persist", "dry_run_end", "fail"]`:
     - `"persist"` **only** when `state["email_sent"] is True` and `state["status"] == "sent"`.
     - `"dry_run_end"` when `state["dry_run"] is True` and `state["status"] == "dry_run_complete"`.
     - `"fail"` in every other case (ensures Node 6 can **never** run after a failed send!).
2. **Implement Node 6 (`make_persist_history_node(config: Config)`) in `src/gcc_news_agent/history.py`:**
   - Defense-in-depth guard at top of node: if `state["dry_run"]` or `not state["email_sent"]`, refuse to write and return `{"history_persisted": False, "status": "failed", "error": "Refused to persist history when email was not sent."}`.
   - Build timestamp `sent_at = datetime.now(ZoneInfo(config.timezone)).isoformat()`.
   - For each `SelectedStory` in `state["selected_stories"]`, construct a `HistoryRecord` (`normalized_url`, `url`, `title`, `published_at`, `sent_at`).
   - Append to existing `state["history_records"]` (do **not** overwrite or prune prior records — retained indefinitely per PRD §12 #7).
   - Guard against duplicate `normalized_url` already present in `history_records` before appending.
   - Call `save_history_atomic(config.history_file_path, updated_records)`.
   - On success, log total stories now tracked and return `{"history_records": updated_records, "history_persisted": True, "status": "completed", "error": None}`.
   - On write failure, log a high-visibility error (`"Email WAS sent, but persisting JSON history failed! Next run may resend these stories."`) and return `{"history_persisted": False, "status": "failed", "error": str(exc)}`.

### Definition of Done
- [ ] `send_email_smtp()` supports both Gmail SSL (`465`) and STARTTLS (`587`) with verified TLS contexts and explicit timeouts.
- [ ] `send_email_node()` never logs credentials and never connects to SMTP when `dry_run=True`.
- [ ] `route_after_send()` permits transitioning to Node 6 **exclusively** when `email_sent is True` and `status == "sent"`.
- [ ] `persist_history_node()` appends new records indefinitely via `save_history_atomic()` and guards against running on unsent or dry-run state.

---

## Step 9: Assemble the LangGraph `StateGraph` Workflow

### Description
Wire all six nodes and all three conditional routing predicates into a single compiled LangGraph `StateGraph(DigestState)`. This realizes the exact architecture diagram in PRD §5.1 as executable, testable code.

- **Previous Step:** Imports the node factories from **Steps 4, 5, 6, 7, and 8** and `DigestState` from **Step 3**.
- **Next Step:** Exports `build_graph(config)` to **Step 10** (the CLI entry point) and **Step 11** (full graph integration tests).

### Step-by-Step Guidance
1. **Implement `src/gcc_news_agent/graph.py`:**
   - Import `END`, `START`, `StateGraph` from `langgraph.graph`.
   - Define stable node name constants:
     - `NODE_FETCH = "fetch_news"`
     - `NODE_DEDUP = "load_history_and_deduplicate"`
     - `NODE_SELECT = "select_and_extract_summaries"`
     - `NODE_RENDER = "render_email"`
     - `NODE_SEND = "send_email"`
     - `NODE_PERSIST = "persist_history"`
   - Implement `route_after_fetch(state: DigestState) -> Literal["deduplicate", "fail"]`:
     - Return `"fail"` if `state["status"] == "failed"` or `state["error"]` is set; else `"deduplicate"`.
   - Implement `route_after_render(state: DigestState) -> Literal["send", "fail"]`:
     - Return `"fail"` if `state["status"] == "failed"` or `state["error"]` is set; else `"send"`.
   - Implement `build_graph(config: Config)` that returns the compiled graph:
     ```python
     workflow = StateGraph(DigestState)
     workflow.add_node(NODE_FETCH, make_fetch_news_node(config))
     workflow.add_node(NODE_DEDUP, make_deduplicate_node(config))
     workflow.add_node(NODE_SELECT, make_select_node(config))
     workflow.add_node(NODE_RENDER, make_render_node(config))
     workflow.add_node(NODE_SEND, make_send_email_node(config))
     workflow.add_node(NODE_PERSIST, make_persist_history_node(config))

     workflow.add_edge(START, NODE_FETCH)
     workflow.add_conditional_edges(
         NODE_FETCH,
         route_after_fetch,
         {"deduplicate": NODE_DEDUP, "fail": END},
     )
     workflow.add_conditional_edges(
         NODE_DEDUP,
         route_after_deduplication,
         {"select": NODE_SELECT, "skip": END, "fail": END},
     )
     workflow.add_conditional_edges(
         NODE_SELECT,
         route_after_selection,
         {"render": NODE_RENDER, "skip": END, "fail": END},
     )
     workflow.add_conditional_edges(
         NODE_RENDER,
         route_after_render,
         {"send": NODE_SEND, "fail": END},
     )
     workflow.add_conditional_edges(
         NODE_SEND,
         route_after_send,
         {"persist": NODE_PERSIST, "dry_run_end": END, "fail": END},
     )
     workflow.add_edge(NODE_PERSIST, END)

     return workflow.compile()
     ```
2. **Add an optional Mermaid inspection helper:**
   - Implement `get_graph_mermaid(config: Config) -> str` returning `build_graph(config).get_graph().draw_mermaid()` so developers can visually verify the compiled graph matches PRD §5.1.
   - **Defense-in-depth error rule:** Every node catches its domain exception (plus unexpected `Exception`, logged via `logger.exception(...)`) and returns `status="failed"` with `error=str(exc)` so the graph always terminates cleanly through `END` without reaching `persist_history`.
3. **Verify graph compilation offline:**
   - Check in PowerShell:
     ```powershell
     python -c "from gcc_news_agent.config import load_config; from gcc_news_agent.graph import get_graph_mermaid; print(get_graph_mermaid(load_config()))"
     ```
   - Visually confirm every edge matches PRD §5.1 (especially `send_email` → `persist_history` **only** on `"persist"`, and `load_history_and_deduplicate` → `END` on `"skip"`).

### Definition of Done
- [ ] `src/gcc_news_agent/graph.py` wires all 6 nodes and all 5 conditional gates cleanly with zero cycles and zero reachable paths from failed send to `persist_history`.
- [ ] `build_graph(config)` compiles cleanly with LangGraph.
- [ ] `get_graph_mermaid(config)` outputs a valid Mermaid diagram matching PRD §5.1.

---

## Step 10: Create CLI Entry Point, Lockfile, and Dry-Run Mode

### Description
Create the runnable command-line entry point (`python -m gcc_news_agent`), add a non-overlapping lockfile so concurrent scheduled/manual invocations cannot corrupt the JSON history file, support safe `--dry-run` preview generation, and map final graph outcomes to deterministic process exit codes.

- **Previous Step:** Invokes `build_graph(config)` from **Step 9** with `load_config()` (**Step 2**), `configure_logging()` (**Step 3**), and `create_initial_state()` (**Step 3**).
- **Next Step:** Gives **Step 11** a clean `main(argv)` entrypoint to test, **Step 12** the `--dry-run` and live commands to execute, and **Step 13** the exact module command Task Scheduler will launch.

### Step-by-Step Guidance
1. **Implement `src/gcc_news_agent/main.py`:**
   - **Argument parser (`parse_args(argv)`):**
     - `--dry-run` (`store_true`): fetch, filter, deduplicate, select, render HTML, write preview to `logs/preview.html`, **do not send email**, **do not update JSON history**.
     - `--env-file` (`Path | None`): optional path to an alternate `.env` file.
     - `--history-file` (`Path | None`): optional override for `HISTORY_FILE_PATH` (handy for smoke testing in Step 12 without touching production history).
     - `--preview-file` (`Path`, default `logs/preview.html`): where `--dry-run` writes the rendered HTML.
   - **Non-overlapping lockfile context manager (`acquire_run_lock(lock_path: Path)`):**
     - Ensure `lock_path.parent.mkdir(parents=True, exist_ok=True)`.
     - Track `acquired = False` and use `os.open(lock_path, os.O_CREAT | os.O_EXCL | os.O_WRONLY)` to write current PID + ISO timestamp, setting `acquired = True`. In `finally`, delete `lock_path` **only if `acquired` is `True`** (never delete another live run's lockfile!).
     - If `FileExistsError`, check whether the lockfile is stale (older than 30 minutes from a crashed process); if stale, log a warning, unlink it, and retry once; otherwise raise a dedicated `RunLockedError` so `main()` logs `"Another run is already in progress; exiting."` and returns exit code `0`.
   - **Execution flow (`main(argv: list[str] | None = None) -> int`):**
     1. Parse CLI args.
     2. Load config via `load_config(args.env_file)`. Apply `dataclasses.replace(config, history_file_path=args.history_file)` if `--history-file` was supplied. On `ConfigError`, print concise message to `stderr` (before logger exists) and return exit code **`2`**.
     3. Configure logging via `configure_logging(config.log_file_path, config.timezone, secrets=(config.smtp_app_password,))`.
     4. Enter `acquire_run_lock(config.log_file_path.parent / "agent.lock")`.
     5. Record `start_monotonic = time.monotonic()`. Build `initial_state = create_initial_state(timezone_name=config.timezone, dry_run=args.dry_run)`.
     6. Wrap `final_state = build_graph(config).invoke(initial_state)` in `try/except Exception` as a final safety net (logging traceback and returning exit code `1`).
     7. If `args.dry_run`: write `email_html` to `args.preview_file` (creating parent dir if needed) and log preview path when non-empty; otherwise log clearly that no preview file was generated because `status` was `skipped_no_unseen` / `skipped_no_valid_stories`.
     8. Log a structured one-line run summary: `run_id`, `status`, `fetched`, `unseen`, `selected`, `email_sent`, `history_persisted`, `duration_s`, and `error` (if any).
     9. Map final `status` to exit codes:
        - **`0`**: `"completed"`, `"skipped_no_unseen"`, `"skipped_no_valid_stories"`, `"dry_run_complete"`.
        - **`1`**: `"failed"`, `"send_failed"`, or any unexpected status / unhandled exception.
        - **`2`**: `ConfigError` (missing/invalid `.env` configuration).
2. **Create `src/gcc_news_agent/__main__.py`:**
   ```python
   from gcc_news_agent.main import main

   raise SystemExit(main())
   ```
3. **Verify CLI and installed console script:**
   ```powershell
   python -m gcc_news_agent --help
   gcc-news-agent --help
   ```

### Definition of Done
- [ ] `python -m gcc_news_agent --help` prints all flags cleanly and exits `0`.
- [ ] Lockfile prevents overlapping runs and cleans itself up reliably on both normal exit and exceptions.
- [ ] `--dry-run` writes `logs/preview.html` without sending email or modifying JSON history.
- [ ] Exit codes are deterministic: `0` (sent / graceful skip / dry-run), `1` (runtime/feed/SMTP/history error), `2` (config error).

---

## Step 11: Write Automated Unit and Integration Tests

### Description
Build a fast, completely offline `pytest` suite covering every module, every PRD edge case, every failure mode in PRD §9.2, XSS/escaping security, and full end-to-end LangGraph execution paths with mocked HTTP and SMTP.

- **Previous Step:** Tests the complete codebase assembled through **Step 10**.
- **Next Step:** Gives confidence to run live dry-run and smoke tests in **Step 12** and satisfies Alpha's review/test quality gate.

### Step-by-Step Guidance
1. **Create test fixtures (`tests/fixtures/` and `tests/conftest.py`):**
   - `tests/fixtures/et_gcc_sample.xml`: valid RSS 2.0 XML containing ~7 items (mix of India GCC stories with HTML tags inside `<description>`, tracking query params in `<link>`, a duplicate URL, a non-India item, and an item with `<script>` tags inside title/summary for XSS testing).
   - `tests/fixtures/et_gcc_malformed.xml`: intentionally broken XML with no entries.
   - `tests/conftest.py`: helper fixture returning a valid `Config` pointed at `tmp_path` (`sent_history.json`, `agent.log`, real `templates/` dir, dummy test credentials `"dummy-app-password"`, `example.com` emails — zero real emails or secrets in tests!).
2. **Create focused test modules:**
   - **`tests/test_config.py`:**
     - Valid `.env` parses cleanly; OS env overrides `.env`.
     - Missing required key raises `ConfigError` listing key name **without** leaking password values.
     - Recipient parsing trims whitespace, ignores trailing comma, deduplicates, rejects header-injection `\r\n` or invalid emails.
     - `MAX_STORIES` outside `1..5` and invalid `TIMEZONE` raise `ConfigError`.
     - `repr(config)` masks `smtp_app_password`.
   - **`tests/test_fetcher.py`:**
     - Valid RSS XML parses title, link, raw summary, and UTC ISO `published_at`.
     - Transient `503` / `Timeout` triggers bounded retry and succeeds on retry.
     - Permanent `404` fails immediately without unnecessary retries.
     - Primary failure + secondary success falls back cleanly to secondary feed.
     - Both feeds failing returns `status="failed"` in node output.
     - Malformed XML with zero entries raises `FetchError`.
   - **`tests/test_history_and_dedup.py`:**
     - `normalize_url()` strips `utm_*`, `fbclid`, `gclid`, fragments, default ports (`:80`, `:443`), trailing slashes, and lowercases scheme/host.
     - Missing JSON file returns `[]` cleanly (first run).
     - Corrupt JSON file raises `HistoryError` and does **not** overwrite the file on disk.
     - `save_history_atomic()` writes valid indented UTF-8 JSON and leaves zero `.tmp` files behind.
     - Cross-run deduplication drops previously sent URLs (even when tracking params differ!).
     - Intra-run deduplication drops duplicate URLs appearing in both primary and secondary feeds.
     - `is_gcc_india_story()` keeps India GCC hub stories (e.g., Bengaluru, Hyderabad, Chennai, Pune) and drops unrelated non-India stories without word-boundary false positives.
     - Zero unseen stories sets `status="skipped_no_unseen"` and routes to `"skip"`.
   - **`tests/test_selector.py`:**
     - 8 unseen → selects exactly 5; 4 unseen → selects 4; 1 unseen → selects 1.
     - Invalid URLs (`javascript:alert(1)`, `data:text/html,...`, relative `/news/1`) are skipped and replaced by the next valid candidate.
     - HTML tags (`<p>`, `<img>`, `<script>alert(1)</script>`, `<br>`) and HTML entities (`&amp;`, `&rsquo;`) are stripped/decoded cleanly with zero leftover markup.
     - Summary longer than `max_summary_chars` truncates cleanly on a word boundary with `"…"`.
     - Empty source `<description>` produces factual fallback text (no hallucination).
     - `published_at` converts accurately from UTC to IST (`+05:30`).
     - If all unseen candidates fail validation, sets `status="skipped_no_valid_stories"`.
   - **`tests/test_renderer.py`:**
     - All dynamic values containing `<script>`, `"`, `'`, `&`, `>` are properly escaped in HTML output.
     - Story summary literally containing `{{FOOTER_NOTE}}` is **not** double-substituted.
     - Zero unresolved `{{PLACEHOLDER}}` tokens remain after rendering.
     - Unsafe `ITEM_URL` raises `RenderError`.
     - Plain-text fallback contains numbered titles, summaries, and URLs.
     - **Reusability test:** rendering with a non-GCC `EmailTemplateContext` (e.g., `"Weekly Engineering Metrics"`) succeeds cleanly with zero GCC strings leaked into the email.
   - **`tests/test_mailer.py`:**
     - Mocked `SMTP_SSL` (port 465) sends MIME message with `plain` + `html` parts, UTF-8 headers, and exact recipient list.
     - Mocked `SMTP` + `starttls` (port 587) calls `starttls()` before `login()`.
     - `SMTPAuthenticationError` sets `email_sent=False`, `status="send_failed"`, and error message contains **no** password.
     - Dry-run mode skips SMTP connection completely.
   - **`tests/test_graph_integration.py`:**
     - **Happy path (7 unseen stories):** sends 5 stories, updates JSON with 5 records, returns `status="completed"`.
     - **Partial digest (3 unseen stories):** sends only 3 stories, updates JSON with 3 records.
     - **Zero unseen (all stories already in JSON):** does **not** invoke SMTP, JSON file mtime/content unchanged, returns `status="skipped_no_unseen"`.
     - **SMTP failure → retry recovery:** first run fails at SMTP → JSON file unchanged → second run succeeds → sends those same stories and persists them!
     - **Dry run:** writes preview HTML, does **not** invoke SMTP, JSON file untouched, returns `status="dry_run_complete"`.
     - **Corrupt JSON history:** fails cleanly before rendering/sending, leaves corrupt file untouched.
   - **`tests/test_main.py`:**
     - Missing `.env` / invalid config returns exit code `2`.
     - `--dry-run` writes `--preview-file` and returns exit code `0` without calling SMTP.
     - `--history-file` overrides `config.history_file_path`.
     - Active lockfile exits cleanly without deleting the existing lockfile; stale lockfile (>30 min) is reclaimed.
     - Graph returning `status="failed"` / `"send_failed"` maps to exit code `1`.
3. **Run the full test suite:**
   ```powershell
   pytest -v
   ```
   Fix every failure before advancing.

### Definition of Done
- [ ] All 8 test modules exist and run 100% offline (no network, no real Gmail SMTP).
- [ ] Zero real email addresses or credentials appear inside `tests/`.
- [ ] `pytest -v` passes with **0 failures** and covers FR-1–FR-9, §7 template escaping/reusability, CLI exit codes/lockfile, and all §9.2 failure scenarios.

---

## Step 12: Perform Manual End-to-End Dry Run and Live Smoke Test

### Description
Validate the agent against the real **ET GCC RSS** feed and real **Gmail SMTP** delivery before scheduling it. Visually inspect the rendered HTML email in a real browser and in real Gmail clients (web & mobile), confirm JSON persistence, and verify zero-duplicate behavior on an immediate second run.

- **Previous Step:** Requires all automated tests in **Step 11** to pass and a valid local `.env` from **Step 2**.
- **Next Step:** Hands a proven, live-verified command to **Step 13** for Windows Task Scheduler automation.

### Step-by-Step Guidance
1. **Run a live dry run against ET GCC RSS:**
   ```powershell
   .\.venv\Scripts\python.exe -m gcc_news_agent --dry-run
   ```
   - Confirm exit code is `0`.
   - Inspect `logs/agent.log`: verify fetched candidate count, India-GCC filtered count, unseen count, and selected count (1–5).
   - Tune `is_gcc_india_story()` **only** if dry-run output clearly shows legitimate India GCC stories dropped or unrelated global stories kept (and re-run `pytest -v` if changed).
2. **Visually inspect `logs/preview.html`:**
   - Open `logs/preview.html` in Chrome/Edge.
   - Check every visual element from PRD §7: accent bar (`#0F4C81`), eyebrow label (`ALPHA BRIEFING`), headline, IST pill, intro line, card left borders, index numbers (`Item 1`–`Item 5`), IST dates, clean plain-text summaries (no leftover HTML tags or entities like `&amp;`), working clickable links to the original ET GCC articles, and footer note.
   - Verify no `{{...}}` placeholders appear anywhere on the page.
3. **Run live SMTP smoke test (single controlled run):**
   - For an isolated test without polluting production history, pass a temporary history file (and optionally test with a single inbox first in `.env`, then restore both PRD-approved recipients `ashwinberyl@gmail.com,gayathrikesavanatcloud@gmail.com`):
     ```powershell
     .\.venv\Scripts\python.exe -m gcc_news_agent --history-file data\smoke_test_history.json
     ```
   - Confirm exit code is `0`.
   - Check inbox (and spam folder on first run; if filtered, mark "Not Spam" and add sender to contacts!).
   - Inspect the received email on **both Gmail web and Gmail mobile**: confirm layout, inline CSS, spacing, readability, clickable links, and accurate sender/subject/date.
   - Inspect `data\smoke_test_history.json`: confirm valid JSON matching schema with `version: 1`, `stories` containing exact sent stories, and `sent_at` timestamps in `+05:30`.
4. **Verify duplicate suppression (immediate second run):**
   ```powershell
   .\.venv\Scripts\python.exe -m gcc_news_agent --history-file data\smoke_test_history.json
   ```
   - If no new articles were published between runs, confirm exit code `0`, `status=skipped_no_unseen`, **no second email** sent, and `smoke_test_history.json` unchanged.
   - *(Note: if ET GCC has >5 unseen stories available, the second run will send the next batch of up to 5 unseen stories — verify zero overlap with the first email's URLs!)*
5. **Clean up temporary smoke-test state and verify production baseline:**
   - Remove `data\smoke_test_history.json` (and run one real baseline send only when ready to start daily tracking in `data\sent_history.json`).
   - Confirm `git status` shows **no** tracked files inside `data/` or `logs/`.

### Definition of Done
- [ ] Live `--dry-run` succeeds (exit `0`), and `logs/preview.html` renders cleanly with accurate GCC-in-India summaries and valid ET GCC links.
- [ ] Live Gmail SMTP smoke test delivers the email cleanly on both Gmail web and mobile with all inline CSS preserved.
- [ ] `sent_history.json` records every sent story with IST timestamps and prevents resending duplicates on a subsequent run.
- [ ] Temporary smoke test files are cleaned up and `.env`, `logs/`, and `data/` remain untracked.

---

## Step 13: Create Windows Runner Script and Configure Windows Task Scheduler (9:15 AM IST + Run on Wake)

### Description
Wrap the Python agent in a reliable Windows PowerShell runner script and register a daily **Windows Task Scheduler** job for **9:15 AM IST** with **run-on-wake catch-up** enabled. This fulfills PRD FR-8 and the asleep-laptop handling in PRD §9.2.

- **Previous Step:** Schedules the exact live-verified command from **Step 12**.
- **Next Step:** Hands the running, scheduled system to **Step 14** for final security/code review and operator documentation.

### Step-by-Step Guidance
1. **Create `scripts/run_daily_digest.ps1`:**
   - Declare `param([Parameter(ValueFromRemainingArguments = $true)][string[]]$AgentArgs)` at the very top so flags like `--dry-run` forward safely to Python (never silently ignored!).
   - Resolves repository root dynamically relative to the script (`$RepoRoot = Split-Path -Parent $PSScriptRoot`).
   - Sets working directory (`Set-Location -LiteralPath $RepoRoot`).
   - Sets `$env:PYTHONIOENCODING = "utf-8"`.
   - Verifies `.venv\Scripts\python.exe` exists; if missing, writes an error and exits `2`.
   - Invokes `& $PythonExe -m gcc_news_agent @AgentArgs` and propagates `$LASTEXITCODE` directly (`exit $LASTEXITCODE`) so Windows Task Scheduler accurately records `0x0` (success) vs non-zero (failure).
   - Test running it from a **different** working directory (e.g., `C:\`) with `--dry-run`:
     ```powershell
     powershell.exe -NoProfile -ExecutionPolicy Bypass -File D:\GithubProjects\alpha\scripts\run_daily_digest.ps1 --dry-run
     ```
     Confirm it writes `logs/preview.html`, does **not** send an email, and exits `0`.
2. **Confirm Windows system timezone is IST:**
   - Run `tzutil /g` and confirm output is **`India Standard Time`** (UTC+05:30). If not, update Windows timezone settings before scheduling 9:15 AM.
3. **Register the scheduled task (`Alpha-Daily-GCC-News-Digest`):**
   - **Option A — PowerShell (repeatable & exact):**
     ```powershell
     $Action = New-ScheduledTaskAction `
         -Execute "powershell.exe" `
         -Argument "-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File `"D:\GithubProjects\alpha\scripts\run_daily_digest.ps1`"" `
         -WorkingDirectory "D:\GithubProjects\alpha"

     $Trigger = New-ScheduledTaskTrigger -Daily -At 9:15AM

     $Settings = New-ScheduledTaskSettingsSet `
         -StartWhenAvailable `
         -AllowStartIfOnBatteries `
         -DontStopIfGoingOnBatteries `
         -RunOnlyIfNetworkAvailable `
         -MultipleInstances IgnoreNew `
         -ExecutionTimeLimit (New-TimeSpan -Minutes 10) `
         -RestartCount 2 `
         -RestartInterval (New-TimeSpan -Minutes 5)

     Register-ScheduledTask `
         -TaskName "Alpha-Daily-GCC-News-Digest" `
         -Description "Runs Alpha Daily GCC India News Digest Agent at 9:15 AM IST with run-on-wake catch-up." `
         -Action $Action `
         -Trigger $Trigger `
         -Settings $Settings
     ```
     *(Adjust `D:\GithubProjects\alpha` if your clone path differs. `-StartWhenAvailable` enables "Run task as soon as possible after a scheduled start is missed" / run-on-wake catch-up. Note: with `-RunOnlyIfNetworkAvailable`, Windows briefly waits for Wi-Fi to reconnect after waking from sleep before starting the script.)*
   - **Option B — Task Scheduler GUI (`taskschd.msc`) verification checklist:**
     - **General:** Name `Alpha-Daily-GCC-News-Digest`, *"Run only when user is logged on"* (simplest for local laptop; avoids stored Windows password prompt).
     - **Triggers:** Daily at **09:15:00**, Enabled.
     - **Actions:** `powershell.exe` with the exact `-File` argument and **Start in** set to `D:\GithubProjects\alpha`.
     - **Conditions:** **Uncheck** *"Start the task only if the computer is on AC power"* (critical for laptops on battery!); **Check** *"Start only if the following network connection is available: Any connection"*.
     - **Settings:** **Check** *"Run task as soon as possible after a scheduled start is missed"*, *"Allow task to be run on demand"*, *"Stop the task if it runs longer than: 10 minutes"*, *"If the task is already running: Do not start a new instance"*, and *"If the task fails, restart every: 5 minutes, up to: 2 times"*.
4. **Verify manual trigger inside Task Scheduler:**
   - Run `Start-ScheduledTask -TaskName "Alpha-Daily-GCC-News-Digest"` (or right-click → **Run** in `taskschd.msc`).
   - Check `(Get-ScheduledTaskInfo -TaskName "Alpha-Daily-GCC-News-Digest").LastTaskResult` equals **`0`** (`0x0`).
   - Confirm a new run entry appears in `logs/agent.log`.
5. **Confirm run-on-wake behavior:**
   - Temporarily test by inspecting `NextRunTime` and confirming `Settings.StartWhenAvailable` is `True`:
     ```powershell
     (Get-ScheduledTask -TaskName "Alpha-Daily-GCC-News-Digest").Settings.StartWhenAvailable
     ```
   - *(Optional live test: temporarily schedule 2 minutes ahead, sleep the laptop for 3 minutes, wake it up, confirm catch-up run fires automatically and sends/logs cleanly, then reset trigger back to **9:15 AM**!)*

### Definition of Done
- [ ] `scripts/run_daily_digest.ps1` runs cleanly from any working directory, sets UTF-8 encoding, and forwards Python's exact exit code.
- [ ] System timezone confirmed as `India Standard Time` (UTC+05:30).
- [ ] Windows Task Scheduler task `Alpha-Daily-GCC-News-Digest` is registered for **9:15 AM Daily** with `StartWhenAvailable=True` (run-on-wake), battery execution allowed, network wait enabled, 10-minute timeout, and `IgnoreNew` overlap protection.
- [ ] On-demand trigger from Task Scheduler exits `0x0` and writes a clean run entry to `logs/agent.log`.

---

## Step 14: Run Security Review, Code Review, and Add Operator Documentation

### Description
Execute Alpha's pre-merge quality, security, and scope-control checks from [README.md](../README.md), verify every single PRD requirement and failure mode is covered, and write a concise operator runbook (`docs/agent-setup.md`) so maintaining the agent months later is effortless.

- **Previous Step:** Reviews and documents the complete, tested, scheduled system from **Steps 1–13**.
- **Next Step:** Prepares a clean, review-ready diff for **Step 15** (pull request, human review, and merge).

### Step-by-Step Guidance
1. **Run a targeted security audit across the repo and staged diff:**
   - Verify no secrets, real passwords, tokens, or `.env` files are tracked:
     ```powershell
     git status
     git ls-files | Select-String -Pattern "\.env$|sent_history|\.log$|preview\.html|\.lock$"
     ```
     Confirm zero matches.
   - Scan source, tests, and `.env.example` for risky patterns (`eval(`, `exec(`, `shell=True`, `verify=False`, `CERT_NONE`, LLM SDK imports, hardcoded app passwords, hardcoded recipient emails):
     ```powershell
     Get-ChildItem -Path src,tests -Filter *.py -Recurse | Select-String -Pattern "eval\(|exec\(|shell=True|verify=False|CERT_NONE|openai|anthropic|gmail\.com|SMTP_APP_PASSWORD\s*=\s*['""]"
     Select-String -Path ".env.example" -Pattern "gmail\.com"
     ```
     Confirm zero unsafe hits (only env key names referenced via `os.getenv`, never literal email addresses or passwords).
   - Verify `pyproject.toml`, `requirements.txt`, and `requirements-dev.txt` contain zero LLM, database, or cloud packages.
   - Manually confirm in code:
     - `html.escape(..., quote=True)` wraps every dynamic value in `renderer.py`.
     - `is_safe_http_url()` runs in both `selector.py` and `renderer.py`.
     - `RedactingISTFormatter` is attached to all log handlers.
     - `save_history_atomic()` runs **only** inside Node 6 after `route_after_send` returns `"persist"`.
2. **Run a code-quality and PRD traceability check:**
   - Re-verify the **PRD Traceability Matrix** at the bottom of this document — every FR-1–FR-9, §7 placeholder, §9 failure mode, and §13.2 checkbox must be satisfied.
   - Re-verify **Non-Goals Guardrail**: no cloud infra, no containers, no external DB/vector store, no LLM calls, no non-Gmail channels, no web dashboard, no modifications to Alpha's root `README.md`.
   - Re-run `pytest -v` one final time if any cleanup edits were made.
   - Review `git diff` line by line for unused imports, dead code, overly broad `except Exception` blocks without logging, or leftover debug prints.
3. **Write a concise operator runbook at `docs/agent-setup.md`:**
   - Keep it practical and short (do **not** overwrite root `README.md`). Include:
     - One-time setup commands (clone, `.venv`, `pip install`, `.env` copy + Gmail App Password creation steps).
     - Running manually (`--dry-run` vs normal run vs `--history-file` smoke test).
     - Registering, checking, running, pausing, and removing the Windows Task Scheduler job (`Alpha-Daily-GCC-News-Digest`).
     - Where to look when something fails (`logs/agent.log`, Task Scheduler Last Run Result, exit codes `0`/`1`/`2`).
     - How to rotate a leaked or expired Gmail App Password immediately (update Google Account → update `.env` → re-run smoke test).
     - How to recover if `data/sent_history.json` is ever corrupted (inspect, restore backup or carefully repair JSON — never blindly delete unless you accept resending recent articles).
     - Quick note on scalability baseline (1 run/day × ≤5 stories ≈ ≤1,825 records/year; indefinite retention stays lightweight for years).

### Definition of Done
- [ ] Security audit finds zero committed secrets, zero hardcoded recipient emails/passwords, zero unsafe HTML/URL handling, and zero disabled TLS verification.
- [ ] Every row in the PRD Traceability Matrix and Non-Goals Guardrail checks out cleanly.
- [ ] `docs/agent-setup.md` exists and covers setup, scheduling, log inspection, password rotation, and JSON recovery.
- [ ] `pytest -v` passes completely after any final edits.

---

## Step 15: Open Pull Request, Complete Human Review, and Verify First Scheduled Runs

### Description
Commit the implementation cleanly on the feature branch, push to GitHub, open a pull request aligned with Alpha's human-in-the-loop workflow, obtain explicit human approval before merging, and verify the first automated 9:15 AM IST runs deliver reliably.

- **Previous Step:** Submits the audited, tested, documented implementation from **Step 14**.
- **Next Step:** **Product Complete** — automated daily GCC-in-India news digest live at 9:15 AM IST!

### Step-by-Step Guidance
1. **Review staged files before committing:**
   ```powershell
   git status
   git diff --stat
   ```
   Confirm only intentional source, template, script, test, config example, and doc files are staged (no `.env`, no `data/`, no `logs/`, no `.venv/`).
2. **Commit with clear, scoped commit message(s):**
   ```powershell
   git add .gitignore .env.example pyproject.toml requirements.txt requirements-dev.txt templates/ src/ scripts/ tests/ docs/agent-setup.md
   git commit -m "Implement Daily GCC India News Digest Agent per PRD"
   ```
   *(Double-check `git show --stat` and verify zero sensitive files were included.)*
3. **Push branch to remote (never push directly to `main`):**
   ```powershell
   git push -u origin feat/daily-news-agent
   ```
4. **Open a pull request against `main` (or `docs/daily-news-agent-prd` if PR `#6` is not yet merged):**
   - Include in the PR description:
     - **Why:** Implements Task 002 (`docs/daily-news-agent-prd.md`) end-to-end.
     - **What:** Summary of the 6-node LangGraph workflow, ET GCC RSS ingestion, URL normalization + atomic JSON history, predefined inline-CSS HTML templates, Gmail SMTP delivery, Windows Task Scheduler wrapper, tests, and operator runbook.
     - **Verification Evidence:** Paste `pytest -v` pass summary, note manual `--dry-run` visual check, note live Gmail web/mobile delivery verification, and confirm Task Scheduler `0x0` manual trigger result.
     - **Security Confirmation:** Confirm `.env`, credentials, and runtime JSON/logs are git-ignored and absent from the diff; no LLM or external DB introduced.
     - **Checklist:** All items from PRD §13.2 marked.
5. **Address review feedback and wait for explicit human approval:**
   - Do **not** self-merge. Per Alpha's [README.md](../README.md), every PR requires review and **explicit human approval** before merging.
   - If reviewers request changes, commit fixes on `feat/daily-news-agent`, re-run `pytest -v`, and reply to every comment before re-requesting review.
6. **Merge and verify first live scheduled morning runs:**
   - After merge, pull `main` locally and confirm Task Scheduler points to the merged clean repo path.
   - Observe the **next two consecutive 9:15 AM IST runs** (including one wake-from-sleep catch-up if convenient):
     - Confirm email arrives cleanly in both recipients' inboxes (`ashwinberyl@gmail.com` and `gayathrikesavanatcloud@gmail.com`).
     - Confirm `logs/agent.log` shows `status=completed` (or `skipped_no_unseen` if no new articles) and exit code `0`.
     - Confirm `data/sent_history.json` grows cleanly with zero duplicate URLs across days.

### Definition of Done
- [ ] All changes committed cleanly on `feat/daily-news-agent` and pushed to `origin` (zero direct commits to `main`).
- [ ] Pull request opened with complete test, dry-run, live smoke test, security, and Task Scheduler evidence.
- [ ] Review comments resolved and explicit human approval granted before merging.
- [ ] First automated 9:15 AM IST scheduled runs succeed with `0x0`, deliver clean HTML digests, and persist deduplicated history indefinitely.

---

## PRD Traceability Matrix

| PRD Reference | Requirement Summary | Covered In |
|---|---|---|
| **FR-1** | Local Python runtime | Step 1, Step 10 |
| **FR-2** | LangGraph `StateGraph` orchestration | Step 3, Step 9 |
| **FR-3** | Up to top 5 news stories strictly on GCCs in India | Step 4, Step 5, Step 6 |
| **FR-4** | Direct source summary (no LLM) + title + source link | Step 4, Step 6, Step 7 |
| **FR-5** | Local JSON tracking file retained indefinitely, skip duplicates | Step 5, Step 8 |
| **FR-6** | Send 1–4 available unseen stories; skip when 0 unseen exist | Step 5, Step 6, Step 9, Step 11 |
| **FR-7** | Predefined HTML + inline CSS template via Gmail SMTP to `.env` recipients | Step 2, Step 7, Step 8, Step 12 |
| **FR-8** | Daily 9:15 AM IST via Windows Task Scheduler with run-on-wake | Step 13, Step 15 |
| **FR-9** | Credentials strictly in git-ignored `.env`, never committed | Step 2, Step 14, Step 15 |
| **§7.2 & §7.3** | Exact outer shell + repeating card placeholders, inline CSS, `html.escape()`, URL validation, reusability | Step 7, Step 11, Step 12 |
| **§9.2 (Row 1)** | RSS timeout/unavailable → timeouts, retries, secondary feed, clean fail | Step 4, Step 11 |
| **§9.2 (Row 2)** | SMTP failure → skip Node 6, clear error log | Step 8, Step 9, Step 11 |
| **§9.2 (Row 3)** | Missing/corrupt JSON → init empty on first run; fail safely on corrupt; atomic replace | Step 5, Step 8, Step 11, Step 14 |
| **§9.2 (Row 4)** | Laptop asleep at 9:15 AM IST → run-on-wake (`StartWhenAvailable`) | Step 13, Step 15 |
| **§9.2 (Row 5)** | Minor URL variations → URL normalization before dedup | Step 5, Step 11 |
| **§9.2 (Row 6)** | Malformed HTML/content → tag stripping, validation, `html.escape()` | Step 6, Step 7, Step 11 |
| **§9.2 (Row 7)** | Zero unseen stories → conditional exit without email or JSON change | Step 5, Step 9, Step 11, Step 12 |
| **§9.2 (Row 8)** | 1–4 unseen stories → send only available ones | Step 6, Step 11 |
| **§9.2 (Row 9)** | Credential leakage → `.env` git-ignored, log redaction, rotation runbook | Step 2, Step 3, Step 14 |
| **§10** | Scalability baseline (1/day, ≤5/day, ~1,825/yr, indefinite JSON) | Step 3, Step 5, Step 14 |
| **§13.2** | All 7 implementation acceptance criteria | Steps 1–15 |

---

## Non-Goals Guardrail Checklist (Confirm Excluded Throughout)

- [ ] No cloud hosting, Docker/containers, or distributed infrastructure introduced.
- [ ] No external database, SQLite schema, or vector store (local JSON file only).
- [ ] No LLM SDKs, API keys, or AI-generated summaries (direct source summary only).
- [ ] No delivery channels other than Gmail SMTP HTML email.
- [ ] No multi-user accounts, authentication flows, or web/mobile dashboard.
- [ ] No unrequested edits to Alpha's root `README.md` roadmap.
