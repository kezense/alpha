# Product Requirements Document (PRD): Daily GCC India News Digest Agent

| Field | Value |
|---|---|
| **Project** | Alpha (`kezense/alpha`) |
| **GitHub Issue** | `#3` — *Task 002: Write the PRD* (`https://github.com/kezense/alpha/issues/3`) |
| **Pull Request** | `#6` — *Add PRD for local daily news digest agent* (`https://github.com/kezense/alpha/pull/6`) |
| **Source Reference** | `todo/002-write-prd.txt` |
| **Assignee** | `@gayathri-kesavan` |
| **Document Status** | Revised — Addressing PR #6 Review |
| **Owner / Maintainer** | `@ashwinberyl` |
| **Target Location** | `docs/daily-news-agent-prd.md` |
| **Scope Type** | Standalone Local Agent |

---

## 1. Overview & Purpose

This Product Requirements Document specifies a **simple, local Python agent built with LangGraph** that runs automatically every morning at **9:15 AM IST** *(updated from 5:00 AM in Issue `#3` per PR `#6` review)* via **Windows Task Scheduler** (with run-on-wake catch-up enabled). On each run, the agent fetches the **top 5 news stories about Global Capability Centers (GCCs) in India**, extracts each story's **short summary directly from the news source** (no LLM required) and a **link to the source**, checks a **local JSON file** to avoid sending previously sent stories, delivers the stories using a **predefined reusable HTML + inline CSS email template via Gmail SMTP**, and updates the JSON file only after delivery succeeds.

The purpose of this document is to define the exact requirements, architecture, technical stack, email template, execution flow, reliability and production feasibility, scalability limits, and use cases for this agent without adding unrequested scope.

---

## 2. Alignment with Alpha (`README.md`)

Per [README.md](../README.md), Alpha is an agent-run software factory built around the vision **"Task in, product out."** and currently in the **idea stage**.

### 2.1 Guiding Principle

> **Agents do the work. A human stays in the loop for every doubt and every risk.**

Applied to this agent:
- **Agents do the work:** The LangGraph agent autonomously executes the daily fetch, deduplication, summary extraction, HTML rendering, and email delivery workflow at 9:15 AM IST.
- **Human in the loop & checks over speed:** Changes to this PRD and any future implementation follow Alpha's contribution workflow — work on a branch, open a pull request, and require review and explicit human approval before merging.
- **Secrets handling:** Consistent with `README.md`, runtime credentials and email configuration (Gmail SMTP app password, sender address, recipient list, and any optional API keys) must never be committed to the repository and must be stored in a git-ignored `.env` file.

### 2.2 Roadmap Context

`README.md` currently tracks seven roadmap stages, all unchecked (`[ ]`):
1. Foundation
2. Lead and architect agents
3. Developer agents
4. Review and test
5. Security and final review
6. Reporter agent
7. End to end

This PRD represents a concrete, self-contained specification artifact aligned with Alpha's workflow (PRD authored inside `docs/`, reviewed via pull request before implementation). It does **not** alter or replace Alpha's core roadmap.

---

## 3. Problem Statement & Goals

### 3.1 Problem

Staying up to date with the latest news about **GCCs in India** manually takes time and risks re-reading the same stories across consecutive days.

### 3.2 Goals

1. Automatically fetch the top 5 news stories about **GCCs in India** once every day.
2. Provide each story with a short summary gathered directly from the news source and a clickable link to its original source.
3. Prevent duplicate stories from being emailed across runs using a local JSON tracking file (retained indefinitely).
4. Deliver the daily digest as a consistent, reusable HTML + inline CSS email through Gmail SMTP.
5. Run hands-free every morning at **9:15 AM IST** using **Windows Task Scheduler** with run-on-wake catch-up enabled.
6. Build the agent workflow in Python using **LangGraph** so the execution steps, state transitions, and error handling are structured, transparent, and maintainable.

### 3.3 Non-Goals (Out of Scope)

The following are explicitly **not** part of the specified agent:
- Cloud hosting, containers, or distributed infrastructure
- External databases or vector stores (state tracking is strictly a local JSON file)
- LLM-based summarization (summaries are taken directly from the news source to avoid token costs and hallucination guardrails)
- Alternative delivery channels beyond Gmail SMTP HTML email
- Multi-user accounts, authentication flows, or web/mobile dashboards
- Unrequested AI workflows beyond fetching, deduplicating, extracting summaries, formatting, and emailing the top 5 GCC-in-India stories

---

## 4. Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| **FR-1** | The agent must run locally using Python. | Task Context |
| **FR-2** | The agent workflow must be orchestrated with **LangGraph**. | Task Context |
| **FR-3** | Each daily run must fetch up to the **top 5 news stories** confined strictly to **GCCs in India**. | Task Context + PR #6 Review |
| **FR-4** | Each story included in the email must contain a **short summary gathered from the news website/feed itself** (no LLM) and a **link to the source** (with its headline/title). | Task Context + PR #6 Review |
| **FR-5** | Previously sent stories must be tracked in a **local JSON file** (retained indefinitely) so duplicates are not resent on future runs. | Task Context + PR #6 Review |
| **FR-6** | When 1–4 unseen stories are available, send only those available stories; when 0 unseen stories exist, skip sending. | PR #6 Review |
| **FR-7** | The selected stories must be rendered using the predefined **HTML + inline CSS email template** (Section 7) and sent via **Gmail SMTP** to the configured recipients (`ashwinberyl@gmail.com` and `gayathrikesavanatcloud@gmail.com`, loaded from `.env` at runtime). | Task Context + PR #6 Review |
| **FR-8** | The agent must execute automatically every morning at **9:15 AM IST** using **Windows Task Scheduler**, configured to run on wake if the system was asleep at the scheduled time. | Task Context (updated per PR #6 Review) |
| **FR-9** | All runtime credentials and sensitive configuration must be read from environment variables / a git-ignored `.env` file and never committed to source control. | `README.md` |

---

## 5. System Architecture

The agent runs as a single, scheduled local Python process invoked by **Windows Task Scheduler**. Internally, **LangGraph** coordinates each stage as a directed state graph over a shared state object.

### 5.1 High-Level Architecture Diagram

```mermaid
flowchart TD
    Sched["Windows Task Scheduler (Daily 9:15 AM IST + Run on Wake)"] --> Entry["Python Entry Point"]
    Env[".env (Git-ignored Credentials & Recipients)"] -.-> Entry
    Entry --> N1

    subgraph LangGraph["LangGraph StateGraph Workflow"]
        direction TB
        N1["Node 1: Fetch GCC India News (ET GCC RSS)"] --> N2["Node 2: Load History & Deduplicate"]
        N2 --> Check{"Unseen stories > 0?"}
        Check -- "No" --> Skip["Exit Gracefully (No Email, JSON Unchanged)"]
        Check -- "Yes" --> N3["Node 3: Select Up to Top 5 & Extract Source Summaries"]
        N3 --> N4["Node 4: Render Predefined HTML + Inline CSS Template"]
        N4 --> N5["Node 5: Send Email via Gmail SMTP"]
        N5 -- "Success" --> N6["Node 6: Persist Sent Stories to Local JSON"]
        N5 -- "Failure" --> Fail["Log Error & Exit (JSON Unchanged)"]
    end

    ExtNews["ET GCC RSS Feed (Primary)"] <--> N1
    JSON[("Local JSON History File (Retained Indefinitely)")] <--> N2
    N6 --> JSON
    N5 --> Gmail["Gmail SMTP Server"]
    Gmail --> Inbox["Recipient Inboxes (HTML Email)"]
```

### 5.2 Architectural Regions

| Region | Responsibility | Input | Output |
|---|---|---|---|
| **Scheduling Layer** | Triggers the Python agent once per day at **9:15 AM IST** using **Windows Task Scheduler**, with run-on-wake catch-up enabled. | Windows system clock (9:15 AM IST) | Invoked Python process |
| **Configuration Layer** | Loads runtime credentials, sender, recipient emails, feed URL, and JSON path from a git-ignored `.env` file. | Local environment / `.env` | Runtime config in memory |
| **Ingestion Region (Node 1)** | Fetches candidate **GCCs in India** news stories from **ET GCC RSS** (`https://gcc.economictimes.indiatimes.com/rss/topstories`, with `/rss/recentstories` as secondary feed). | ET GCC RSS XML feed | Raw list of candidate stories (title, URL, source summary/description, publish date) |
| **Deduplication & State Region (Nodes 2 & 6)** | Reads previously sent story records from the local JSON file, filters out duplicates before selection, and persists newly sent stories **only after** email delivery succeeds. History is retained indefinitely. | Candidate stories + local JSON file | Filtered unseen stories (Node 2); updated JSON file (Node 6) |
| **Selection & Summary Extraction Region (Node 3)** | Selects up to the top 5 unseen stories (sending only the available 1–4 if fewer than 5 exist) and extracts/cleans the short summary provided directly by the news source. | Unseen candidate stories | Final list of 1–5 `{title, summary, url, published_at}` entries |
| **Formatting Region (Node 4)** | Populates the predefined, reusable HTML + inline CSS template (Section 7) with safely escaped values for the date and selected stories. | Final story list + HTML template | HTML email payload (and subject line) |
| **Delivery Region (Node 5)** | Authenticates with Gmail SMTP over TLS/SSL using credentials from `.env` and transmits the HTML email to the configured recipients. | HTML payload + SMTP credentials + recipient list | Delivery confirmation / error status |

> **Key Reliability Ordering:** Node 6 (writing to the local JSON file) intentionally runs **after** Node 5 (Gmail SMTP send succeeds). If sending fails, stories are not falsely marked as sent and remain eligible on the next run.

---

## 6. Tech Stack & Component Mapping

| Agent Region | Technology / Technique | Status | How It Is Used & Why It Is Useful |
|---|---|---|---|
| **Core Runtime** | **Python** | Specified | Executes the agent locally with strong ecosystem support for LangGraph, RSS parsing, JSON handling, and SMTP email delivery. |
| **Workflow Orchestration** | **LangGraph** (`StateGraph`) | Specified | Models the pipeline (fetch → deduplicate → select & extract summary → render template → send → persist) as explicit nodes sharing typed state. Isolates each step, simplifies testing, and supports conditional branching (skipping send when 0 unseen stories remain). |
| **News Fetching** | **ET GCC RSS** (`https://gcc.economictimes.indiatimes.com/rss/topstories`) + Python **`feedparser`** (standard RSS parser) | Decided (PR #6 Review) | Free, structured, official RSS feed from *The Economic Times* dedicated to Global Capability Centres in India — no API key, no 12-hour delay, and more reliable than brittle HTML scraping. |
| **Summarization** | **Direct source summary extraction** (RSS `<description>` / snippet cleanup via HTML tag stripping) | Decided (PR #6 Review) | Reuses the summary published by the news website itself. Avoids LLM token costs, latency, and hallucination risk/guardrails. |
| **State Tracking / Deduplication** | **Local JSON file** (Python standard library `json`) | Specified | Stores previously sent story identifiers on disk indefinitely (e.g., normalized URL, title, sent timestamp). Zero external database setup, human-readable, works offline between runs. |
| **Email Formatting** | **Predefined reusable HTML + inline CSS template** + `email.mime` / `html.escape` | Decided (PR #6 Review) | Ensures identical, polished rendering across email clients every day and supports reuse for other notification/digest workflows. `html.escape` prevents broken markup and HTML injection. |
| **Email Delivery** | **Gmail SMTP** (Python standard library `smtplib` over TLS/SSL) | Specified | Connects securely to Gmail's SMTP server using a Gmail App Password from `.env` to send HTML emails without running a local mail server. |
| **Secrets & Configuration** | Git-ignored **`.env`** file / OS environment variables (e.g., `python-dotenv`) | Aligned with `README.md` | Stores SMTP credentials, sender email, and recipient emails (`ashwinberyl@gmail.com`, `gayathrikesavanatcloud@gmail.com`) out of Git history. |
| **Automation / Scheduling** | **Windows Task Scheduler** (daily at **9:15 AM IST** + run on wake) | Decided (PR #6 Review) | Triggers the Python script automatically at a practical morning time when the laptop is normally awake, and catches up if the machine was asleep at 9:15 AM IST. |

### 6.1 News Source Evaluation (GCCs in India)

Per PR `#6` review, free APIs, official RSS feeds, and web scraping were compared for **GCCs in India**:

| Option | Cost / Limits | Delay & Content | Reliability / Maintenance | Verdict |
|---|---|---|---|---|
| **ET GCC RSS** (`gcc.economictimes.indiatimes.com/rss/topstories`, `/rss/recentstories`) | Free, no API key required | Real-time feed items with source summary (`<description>`) and link | High — dedicated India GCC vertical from *The Economic Times* | **Selected Primary Source** |
| **Google News RSS** (`news.google.com/rss/search?q=Global+Capability+Center+India&hl=en-IN&gl=IN&ceid=IN:en`) | Free, no API key required | Near real-time, aggregates multiple publications (wrapped redirect URLs, minimal summary) | Medium–High — useful backup if broader multi-publisher coverage is needed | Optional Fallback |
| **NewsData.io** (free tier) | 200 credits/day, up to 10 articles/credit | **12-hour delay**, full content unavailable on free tier, 100-char query limit | Medium — API key needed, general news index rather than GCC-dedicated | Not Primary |
| **GNews.io** (free tier) | 100 req/day, up to 10 articles/req | **12-hour delay**, content truncated (~250 chars), non-commercial only | Medium — API key needed, general news index | Not Primary |
| **Direct web scraping** | Free (no API key) | Full page text available | Low — breaks when site HTML/layout changes, may conflict with terms/bot checks | Avoid Unless Needed |

> **Scope note:** ET GCC covers GCC news in India (and occasionally global GCC context). If needed during implementation, Node 1/Node 3 can apply a lightweight filter on title/description (or feed category) to keep items focused strictly on India-related GCC stories.

---

## 7. Predefined Reusable HTML + Inline CSS Email Template

Per PR `#6` review, the agent uses a **fixed, distinguished, email-client-safe HTML + inline CSS template** so every daily email renders consistently. All styles are **inline** and layout uses **HTML tables** so rendering stays uniform across Gmail (web & mobile), Outlook, and other email clients.

Because placeholders are generic, the exact same template can be reused for **other digests, alerts, or project reports** without redesign.

### 7.1 Template Placeholders

| Placeholder | Purpose (Daily GCC Digest Example) |
|---|---|
| `{{BRAND_NAME}}` | Sender/project eyebrow label (e.g., `ALPHA BRIEFING`) |
| `{{EMAIL_TITLE}}` | Main header title (e.g., `Top GCC News in India`) |
| `{{EDITION_META}}` | Date/schedule pill (e.g., `30 Dec 2026 • 9:15 AM IST`) |
| `{{INTRO_LINE}}` | One-line context sentence (e.g., `Today's curated digest of Global Capability Center news across India.`) |
| `{{ITEMS_HTML}}` | Repeated card markup rendered from Section 7.3 for each selected story (1–5 items) |
| `{{FOOTER_NOTE}}` | Short footer line (e.g., `Automated daily briefing • Summaries sourced directly from the original publishers.`) |

*(All dynamic values inserted into placeholders **must** be escaped with `html.escape()` before rendering. URLs must be validated to start with `http://` or `https://`.)*

### 7.2 Outer Email Shell Template (`template.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{EMAIL_TITLE}}</title>
</head>
<body style="margin:0; padding:0; background-color:#F3F5F8; font-family:-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; color:#1F2937;">
  <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#F3F5F8; padding:32px 16px;">
    <tr>
      <td align="center">
        <!-- Main Container -->
        <table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0" style="width:100%; max-width:600px; background-color:#FFFFFF; border:1px solid #E5E7EB; border-radius:12px; overflow:hidden; box-shadow:0 4px 16px rgba(15, 23, 42, 0.06);">
          
          <!-- Accent Bar -->
          <tr>
            <td style="height:4px; background-color:#0F4C81; font-size:0; line-height:0;">&nbsp;</td>
          </tr>

          <!-- Header -->
          <tr>
            <td style="padding:28px 32px 20px 32px; background-color:#FFFFFF; border-bottom:1px solid #E5E7EB;">
              <p style="margin:0 0 8px 0; font-size:11px; font-weight:700; letter-spacing:1.4px; text-transform:uppercase; color:#0F4C81;">
                {{BRAND_NAME}}
              </p>
              <h1 style="margin:0 0 10px 0; font-size:24px; line-height:1.25; font-weight:700; color:#111827;">
                {{EMAIL_TITLE}}
              </h1>
              <span style="display:inline-block; padding:4px 10px; font-size:12px; font-weight:500; color:#374151; background-color:#F3F4F6; border-radius:999px;">
                {{EDITION_META}}
              </span>
              <p style="margin:14px 0 0 0; font-size:14px; line-height:1.55; color:#4B5563;">
                {{INTRO_LINE}}
              </p>
            </td>
          </tr>

          <!-- Items Body -->
          <tr>
            <td style="padding:24px 32px 8px 32px; background-color:#FFFFFF;">
              {{ITEMS_HTML}}
            </td>
          </tr>

          <!-- Footer -->
          <tr>
            <td style="padding:20px 32px 24px 32px; background-color:#F9FAFB; border-top:1px solid #E5E7EB;">
              <p style="margin:0; font-size:12px; line-height:1.5; color:#6B7280; text-align:center;">
                {{FOOTER_NOTE}}
              </p>
            </td>
          </tr>

        </table>
      </td>
    </tr>
  </table>
</body>
</html>
```

### 7.3 Repeating Item Card Snippet (`item_card.html`)

```html
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="margin:0 0 18px 0; background-color:#F9FAFB; border:1px solid #E5E7EB; border-left:4px solid #0F4C81; border-radius:8px;">
  <tr>
    <td style="padding:18px 20px;">
      <p style="margin:0 0 6px 0; font-size:11px; font-weight:700; letter-spacing:0.8px; text-transform:uppercase; color:#6B7280;">
        Item {{ITEM_INDEX}} &middot; {{ITEM_META}}
      </p>
      <h2 style="margin:0 0 8px 0; font-size:17px; line-height:1.35; font-weight:600; color:#111827;">
        <a href="{{ITEM_URL}}" target="_blank" rel="noopener noreferrer" style="color:#111827; text-decoration:none;">
          {{ITEM_TITLE}}
        </a>
      </h2>
      <p style="margin:0 0 12px 0; font-size:14px; line-height:1.6; color:#374151;">
        {{ITEM_SUMMARY}}
      </p>
      <a href="{{ITEM_URL}}" target="_blank" rel="noopener noreferrer" style="display:inline-block; font-size:13px; font-weight:600; color:#0F4C81; text-decoration:none;">
        Read original article &rarr;
      </a>
    </td>
  </tr>
</table>
```

---

## 8. How It Actually Works (End-to-End Execution Flow)

1. **9:15 AM IST Trigger:** **Windows Task Scheduler** launches the local Python entry point using the configured working directory and Python environment. If the laptop was asleep at 9:15 AM IST, Windows Task Scheduler runs the task as soon as the machine wakes up.
2. **Configuration Load:** The entry point reads required runtime settings (Gmail SMTP host/port, SMTP App Password, sender address, recipient list, RSS feed URL, JSON file path) from environment variables / `.env`. If required configuration is missing, the process exits early with a non-zero status and logs the reason.
3. **Graph Invocation:** The LangGraph `StateGraph` starts with an initialized state object.
4. **Fetch News (Node 1):** Uses `feedparser` to fetch the **ET GCC RSS feed** (`https://gcc.economictimes.indiatimes.com/rss/topstories`, falling back to `/rss/recentstories` if configured) and parses candidate GCC-in-India stories (title, link, source summary/description, published timestamp).
5. **Load History & Deduplicate (Node 2):** Reads the local JSON tracking file. If the file does not exist (first run), it initializes an empty history structure in memory. Candidate stories whose normalized URL already exists in the history are filtered out.
6. **Select Top 5 & Extract Source Summaries (Node 3):**
   - *Edge case — 0 unseen stories:* A conditional edge in LangGraph exits gracefully without sending an empty email and without modifying the JSON file.
   - *Edge case — 1 to 4 unseen stories:* Selects and sends **only the available unseen stories** (per PR `#6` review).
   - *Normal case — 5+ unseen stories:* Selects the top 5 unseen stories.
   - For each selected story, extracts and cleans the summary directly from the news website/feed entry (stripping stray HTML tags, trimming whitespace, no LLM call) and validates the source URL.
7. **Render HTML Email (Node 4):** Escapes all dynamic text via `html.escape()`, populates the repeating card snippet (Section 7.3) for each selected story, injects it into the outer email shell template (Section 7.2), and builds the MIME email payload.
8. **Send via Gmail SMTP (Node 5):** Opens a TLS/SSL-encrypted SMTP connection to Gmail, authenticates using the `.env` credentials, and delivers the email to `ashwinberyl@gmail.com` and `gayathrikesavanatcloud@gmail.com` (loaded from `.env`).
9. **Persist Sent History (Node 6):** **Only if** Node 5 succeeds, appends the newly sent stories (normalized URL, title, sent timestamp) to the local JSON file using an atomic write pattern (write temporary file → replace target file). Entries are **retained indefinitely**.
10. **Exit:** The process terminates cleanly so no resident background process stays running until the next day at 9:15 AM IST.

---

## 9. Reliability & Production Feasibility

### 9.1 Production Feasibility

Yes — this architecture is **feasible for reliable daily local operation** because:
- It relies on mature, zero/low-cost components (Python, LangGraph, `feedparser`, ET GCC RSS, JSON file storage, Gmail SMTP, Windows Task Scheduler).
- Gathering summaries directly from the RSS feed/website eliminates LLM API costs, rate limits, and hallucination risk.
- Running at **9:15 AM IST** with Windows Task Scheduler run-on-wake matches real laptop usage far better than 5:00 AM.
- It executes as a short-lived batch job once every 24 hours rather than a continuously running service.

### 9.2 Reliability Considerations & Failure Modes

| Failure Scenario | Impact | Handling Within Current Architecture |
|---|---|---|
| **RSS feed temporarily unavailable or times out** | No stories fetched for that run. | Enforce HTTP request timeouts; allow bounded retries; optionally check secondary `/rss/recentstories` feed; fail cleanly without sending a broken email or updating the JSON file. |
| **Gmail SMTP authentication or network failure** | Email is not delivered. | Do not run Node 6 (history persistence) on send failure so stories remain unseen and are eligible on the next run. Surface a clear error in execution logs. |
| **Corrupted or missing local JSON file** | Deduplication fails or duplicates resend. | Create an empty history structure when the file is missing (first run). Use atomic file replacement (write temp file → rename) on updates so an interrupted write cannot leave half-written JSON. |
| **Laptop is asleep or powered off at 9:15 AM IST** | Scheduled run would be missed. | Schedule at **9:15 AM IST** (when the laptop is normally awake) and enable **Windows Task Scheduler's** *"Run task as soon as possible after a scheduled start is missed"* (run-on-wake / catch-up) setting. |
| **Duplicate story URLs across runs (minor URL variations)** | Same story sent twice. | Normalize URLs (e.g., trim whitespace, consistent casing for scheme/host, strip tracking parameters) before comparing against the JSON history file. |
| **Malformed story content or HTML characters** | Broken email layout or rendering issues. | Use the **predefined HTML + inline CSS template** (Section 7); strip HTML tags from feed snippets; validate non-empty title, summary, and HTTP(S) URL; escape all dynamic fields with `html.escape()`. |
| **Zero new stories available** | Empty or misleading email. | LangGraph conditional edge detects 0 unseen stories and exits cleanly without sending an email. |
| **Fewer than 5 new stories available (1–4)** | Partial digest. | Send only the available unseen stories (per PR `#6` review). |
| **Credential leakage** | Unauthorized Gmail account access. | Store SMTP credentials and runtime `.env` config exclusively in a git-ignored `.env` file (per `README.md`), never commit secrets to Git, and rotate any leaked credential immediately. |

---

## 10. Scalability

Because this agent is intentionally designed as a **simple, local, single-user daily job**, its scalability profile is well-suited to initial stages (approved in PR `#6` review) with clear natural boundaries:

| Dimension | Current Capacity / Behavior | Natural Bottleneck |
|---|---|---|
| **Execution frequency** | 1 run per day at 9:15 AM IST (very low load). | Increasing frequency heavily would encounter feed polling etiquette/rate limits and SMTP throttling. |
| **Stories per digest** | Up to 5 stories per email (1–4 if fewer unseen stories exist). | Fetching/rendering far more stories per run increases email length and run time. |
| **Local JSON history file** | Retained indefinitely; holds thousands of sent records easily (typically a few hundred KB to a few MB over years at ≤5 stories/day ≈ ≤1,825 records/year). | Linear read/write parsing of the full file on each run — acceptable for initial stages and multi-year daily single-job volumes, unsuitable only for high-throughput concurrent workloads. |
| **Gmail SMTP delivery** | Well within Gmail's personal daily sending limits for one daily email to 2 recipients. | Not designed for high-volume bulk mailing or large recipient lists. |
| **Single-machine scheduling** | Ideal for one local Windows laptop and one scheduled job. | Tied to one host machine's uptime, timezone (IST), and local JSON file state; not horizontally scalable without changing the specified architecture. |

*Summary:* At the specified scale (**1 run/day × up to 5 stories/day ≈ 1,825 stories/year**), indefinite local JSON storage, LangGraph single-run execution, Gmail SMTP, and Windows Task Scheduler scale comfortably for initial stages and multi-year use.

---

## 11. Use Cases

1. **Daily GCC India Market Briefing:** Recipients receive a concise, deduplicated email every morning at 9:15 AM IST containing up to the top 5 GCC-in-India news stories with source-provided summaries and clickable links.
2. **Solo Builder / Founder Catch-Up:** Stays informed on India's GCC ecosystem once a day without manually browsing sites or tracking previously read articles.
3. **Reusable Digest Email Pattern:** The predefined inline-CSS HTML template (Section 7) provides a clean, consistent format that can be reused directly for future Alpha notifications or digest emails.
4. **Low-Cost Local Automation:** Runs locally on Windows using a free official RSS feed, Gmail SMTP, and Windows Task Scheduler — with no LLM token costs and no cloud hosting required.
5. **Reference Agent Workflow for Alpha:** Demonstrates Alpha's PR-reviewed PRD and human-in-the-loop specification process from `README.md`.

---

## 12. Resolved Decisions (Confirmed in PR #6 Review)

All seven previously open decisions from Section 11 of the initial draft were resolved during PR `#6` review:

| # | Item | Final Decision |
|---|---|---|
| **1** | **News source / API** | **ET GCC RSS** (`https://gcc.economictimes.indiatimes.com/rss/topstories`, secondary `/rss/recentstories`), parsed with Python `feedparser`. See comparison in Section 6.1. |
| **2** | **Summarization method** | **Gather summary directly from the news website/RSS feed** (no LLM — avoids extra tokens and hallucination guardrails). |
| **3** | **News topic / category / region** | **Only news about GCCs in India** (Global Capability Centers in India). |
| **4** | **Recipient email address(es)** | `ashwinberyl@gmail.com` and `gayathrikesavanatcloud@gmail.com` *(configured at runtime via git-ignored `.env`)*. |
| **5** | **Schedule, OS & timezone** | **9:15 AM IST** (UTC+05:30) via **Windows Task Scheduler** with **run-on-wake** catch-up enabled. |
| **6** | **Fewer than 5 unseen stories (1–4)** | **Send only the available ones** (skip sending only when 0 unseen stories exist). |
| **7** | **JSON history retention policy** | **Retain indefinitely** to keep it simple. |

---

## 13. Acceptance Criteria & Definition of Done

### 13.1 For This PRD (Current Task)
- [x] PRD document is written and placed in the `docs/` folder (`docs/daily-news-agent-prd.md`).
- [x] Covers full architecture, tech stack (mapped by region and usefulness), reusable HTML + inline CSS email template, news source comparison, end-to-end execution flow, reliability & production feasibility, scalability, and use cases.
- [x] Aligned with `README.md` vision, guiding principle, roadmap, and contribution rules.
- [x] All 14 inline review comments on PR `#6` addressed and all open decisions resolved.
- [ ] Updated commit pushed to `docs/daily-news-agent-prd` and PR `#6` approved and merged by maintainer (no direct commits to `main`).

### 13.2 For Future Implementation (Based on This PRD)
- [ ] Python agent runs locally and uses LangGraph to orchestrate its workflow.
- [ ] Fetches GCC-in-India stories from ET GCC RSS and extracts short summaries directly from the source (no LLM).
- [ ] Selects up to the top 5 unseen stories (sends 1–4 available ones; skips when 0 unseen exist).
- [ ] Tracks previously sent stories indefinitely in a local JSON file with atomic writes and skips duplicates.
- [ ] Renders the predefined HTML + inline CSS email template (Section 7) with escaped values.
- [ ] Sends the email via Gmail SMTP to recipients loaded from a git-ignored `.env` file.
- [ ] Runs automatically every morning at **9:15 AM IST** via **Windows Task Scheduler** with run-on-wake enabled.
