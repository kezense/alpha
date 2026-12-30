# Product Requirements Document (PRD): Daily News Digest Agent

| Field | Value |
|---|---|
| **Project** | Alpha (`kezense/alpha`) |
| **GitHub Issue** | `#3` — *Task 002: Write the PRD* (`https://github.com/kezense/alpha/issues/3`) |
| **Source Reference** | `todo/002-write-prd.txt` |
| **Assignee** | `@gayathri-kesavan` |
| **Document Status** | Draft — For Review |
| **Owner / Maintainer** | `@ashwinberyl` |
| **Target Location** | `docs/daily-news-agent-prd.md` |
| **Scope Type** | Standalone Local Agent |

---

## 1. Overview & Purpose

This Product Requirements Document specifies a **simple, local Python agent built with LangGraph** that runs automatically every morning at **5:00 AM** via the operating system's task scheduler. On each run, the agent fetches the **top 5 news stories** of the day, prepares each story with a **short summary** and a **link to the source**, checks a **local JSON file** to avoid sending previously sent stories, updates that JSON file, and delivers the stories as an **HTML email via Gmail SMTP**.

The purpose of this document is to define the exact requirements, architecture, technical stack, execution flow, reliability and production feasibility, scalability limits, and use cases for this agent without adding unrequested scope.

---

## 2. Alignment with Alpha (`README.md`)

Per [README.md](../README.md), Alpha is an agent-run software factory built around the vision **"Task in, product out."** and currently in the **idea stage**.

### 2.1 Guiding Principle

> **Agents do the work. A human stays in the loop for every doubt and every risk.**

Applied to this agent:
- **Agents do the work:** The LangGraph agent autonomously executes the daily fetch, deduplication, summarization, formatting, and email delivery workflow at 5:00 AM.
- **Human in the loop & checks over speed:** Changes to this PRD and any future implementation follow Alpha's contribution workflow — work on a branch, open a pull request, and require review and explicit human approval before merging.
- **Secrets handling:** Consistent with `README.md`, credentials (such as Gmail SMTP authentication credentials and any API keys for open decisions below) must never be committed to the repository and must be stored in a git-ignored `.env` file.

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

Staying up to date with the top daily news manually takes time and risks re-reading the same stories across consecutive days.

### 3.2 Goals

1. Automatically fetch the top 5 news stories once every day.
2. Provide each story with a short summary and a clickable link to its original source.
3. Prevent duplicate stories from being emailed across runs using a local JSON tracking file.
4. Deliver the daily digest as a readable HTML email through Gmail SMTP.
5. Run hands-free every morning at 5:00 AM using the operating system's native task scheduler on a local machine.
6. Build the agent workflow in Python using **LangGraph** so the execution steps, state transitions, and error handling are structured, transparent, and maintainable.

### 3.3 Non-Goals (Out of Scope)

The following are explicitly **not** part of the specified agent:
- Cloud hosting, containers, or distributed infrastructure
- External databases or vector stores (state tracking is strictly a local JSON file)
- Alternative delivery channels beyond Gmail SMTP HTML email
- Multi-user accounts, authentication flows, or web/mobile dashboards
- Unrequested AI workflows beyond fetching, deduplicating, summarizing, formatting, and emailing the top 5 stories

---

## 4. Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| **FR-1** | The agent must run locally using Python. | Task Context |
| **FR-2** | The agent workflow must be orchestrated with **LangGraph**. | Task Context |
| **FR-3** | Each daily run must fetch the **top 5 news stories**. | Task Context |
| **FR-4** | Each story included in the email must contain a **short summary** and a **link to the source** (with its headline/title). | Task Context |
| **FR-5** | Previously sent stories must be tracked in a **local JSON file** so duplicates are not resent on future runs. | Task Context |
| **FR-6** | The selected stories must be formatted and sent as an **HTML email** via **Gmail SMTP**. | Task Context |
| **FR-7** | The agent must execute automatically **every morning at 5:00 AM** using the **OS task scheduler**. | Task Context |
| **FR-8** | All credentials and sensitive configuration must be read from environment variables / a git-ignored `.env` file and never committed to source control. | `README.md` |

---

## 5. System Architecture

The agent runs as a single, scheduled local Python process invoked by the OS task scheduler. Internally, **LangGraph** coordinates each stage as a directed state graph over a shared state object.

### 5.1 High-Level Architecture Diagram

```mermaid
flowchart TD
    Sched["OS Task Scheduler (Daily at 5:00 AM Local Time)"] --> Entry["Python Entry Point"]
    Env[".env (Git-ignored Credentials & Config)"] -.-> Entry
    Entry --> N1

    subgraph LangGraph["LangGraph StateGraph Workflow"]
        direction TB
        N1["Node 1: Fetch News Stories"] --> N2["Node 2: Load History & Deduplicate"]
        N2 --> Check{"Unseen stories > 0?"}
        Check -- "No" --> Skip["Exit Gracefully (No Email, JSON Unchanged)"]
        Check -- "Yes" --> N3["Node 3: Select Top 5 & Generate Short Summaries"]
        N3 --> N4["Node 4: Render HTML Email"]
        N4 --> N5["Node 5: Send Email via Gmail SMTP"]
        N5 -- "Success" --> N6["Node 6: Persist Sent Stories to Local JSON"]
        N5 -- "Failure" --> Fail["Log Error & Exit (JSON Unchanged)"]
    end

    ExtNews["News Source (TBD)"] <--> N1
    JSON[("Local JSON History File")] <--> N2
    N6 --> JSON
    N5 --> Gmail["Gmail SMTP Server"]
    Gmail --> Inbox["Recipient Inbox (HTML Email)"]
```

### 5.2 Architectural Regions

| Region | Responsibility | Input | Output |
|---|---|---|---|
| **Scheduling Layer** | Triggers the Python agent once per day at 5:00 AM local time. | System clock (5:00 AM schedule) | Invoked Python process |
| **Configuration Layer** | Loads runtime settings and secrets from a git-ignored `.env` file. | Local environment / `.env` | Runtime config in memory |
| **Ingestion Region (Node 1)** | Fetches candidate top news stories for the day. | News source endpoint (TBD) | Raw list of candidate stories (headline, URL, content/snippet, metadata) |
| **Deduplication & State Region (Nodes 2 & 6)** | Reads previously sent story records from the local JSON file, filters out duplicates before selection, and persists newly sent stories **only after** email delivery succeeds. | Candidate stories + local JSON file | Filtered unseen stories (Node 2); updated JSON file (Node 6) |
| **Summarization & Selection Region (Node 3)** | Selects up to the top 5 unseen stories and ensures each has a short summary and valid source link. | Unseen candidate stories | Final list of up to 5 `{title, summary, url}` entries |
| **Formatting Region (Node 4)** | Builds a clean HTML email body containing the date and the selected stories (summary + clickable source link). | Final story list | HTML email payload (and subject line) |
| **Delivery Region (Node 5)** | Authenticates with Gmail SMTP over TLS/SSL and transmits the HTML email. | HTML payload + SMTP credentials | Delivery confirmation / error status |

> **Key Reliability Ordering:** Node 6 (writing to the local JSON file) intentionally runs **after** Node 5 (Gmail SMTP send succeeds). If sending fails, stories are not falsely marked as sent and remain eligible on the next run.

---

## 6. Tech Stack & Component Mapping

The table below distinguishes **explicitly specified technologies** from **standard Python runtime primitives** needed to fulfill them and **open decisions (TBD)** that have not been specified in the task context.

| Agent Region | Technology / Technique | Status | How It Is Used & Why It Is Useful |
|---|---|---|---|
| **Core Runtime** | **Python** | Specified | Executes the agent locally with strong ecosystem support for LangGraph, JSON handling, and SMTP email delivery. |
| **Workflow Orchestration** | **LangGraph** (`StateGraph`) | Specified | Models the pipeline (fetch → deduplicate → summarize → format → send → persist) as explicit nodes sharing typed state. Useful because each step is isolated, easier to test, easier to reason about, and supports conditional branching (e.g., skipping send if no unseen stories remain). |
| **State Tracking / Deduplication** | **Local JSON file** (Python standard library `json`) | Specified | Stores identifiers of previously sent stories on disk (e.g., canonical URL and sent timestamp). Useful because it requires zero external database setup, is human-readable, works completely offline between runs, and keeps local complexity minimal. |
| **News Fetching** | News source / feed / API | **TBD** (not specified) | Retrieves daily top news items with source URLs and text/metadata needed for summarization. Selection must be confirmed before implementation. |
| **Summarization** | Summarization method / LLM or source-provided summary | **TBD** (not specified) | Produces a concise, readable short summary for each of the top 5 stories. Selection must be confirmed before implementation. |
| **Email Formatting** | HTML email construction (Python standard library `email.mime` / `html.escape`) | Standard implementation of specified HTML email | Produces MIME multipart/alternative email messages with safely escaped HTML content so summaries render cleanly across email clients and avoid broken markup. |
| **Email Delivery** | **Gmail SMTP** (Python standard library `smtplib` over TLS/SSL) | Specified | Connects securely to Gmail's SMTP server using credentials from `.env` (such as a Gmail App Password) to send the HTML digest without running a local mail server. |
| **Secrets & Configuration** | Git-ignored **`.env`** file / OS environment variables | Aligned with `README.md` | Keeps SMTP credentials and any future API keys out of Git history while making configuration easy to manage locally. |
| **Automation / Scheduling** | **OS Task Scheduler** (e.g., Windows Task Scheduler on Windows, `cron` on Linux, `launchd` on macOS) | Specified | Triggers the Python script automatically at 5:00 AM daily without requiring a persistent background daemon or cloud scheduler. |

---

## 7. How It Actually Works (End-to-End Execution Flow)

1. **5:00 AM Trigger:** The OS task scheduler launches the local Python entry point using the configured working directory and Python environment.
2. **Configuration Load:** The entry point reads required settings (Gmail SMTP host/port, sender/recipient addresses, credentials, JSON file path) from environment variables / `.env`. If required configuration is missing, the process exits early with a non-zero status and logs the reason.
3. **Graph Invocation:** The LangGraph `StateGraph` starts with an empty/initialized state dictionary.
4. **Fetch News (Node 1):** The node queries the configured news source (TBD) to obtain ranked candidate stories for the day, capturing at least each story's title, source link, and source text/snippet.
5. **Load History & Deduplicate (Node 2):** The node reads the local JSON tracking file. If the file does not yet exist (first run), it initializes an empty history structure in memory. Candidate stories whose identifier (e.g., normalized URL) already appears in the history are filtered out.
6. **Select Top 5 & Summarize (Node 3):** From the remaining unseen stories, the node selects up to 5 top stories. For each selected story, it ensures a short summary and valid source link are present.
   - *Edge case — 0 unseen stories:* Using a conditional edge in LangGraph, the graph halts gracefully without sending an empty email and without modifying the JSON file.
   - *Edge case — 1 to 4 unseen stories:* Sends only the available unseen stories (or follows the decision captured in Section 11).
7. **Render HTML Email (Node 4):** Formats the selected stories into an HTML email containing the digest date, each story's title, its short summary, and a clickable link to the source. Dynamic text is HTML-escaped before insertion.
8. **Send via Gmail SMTP (Node 5):** Opens a TLS/SSL-encrypted SMTP connection to Gmail, authenticates using the configured credentials from `.env`, and sends the message.
9. **Persist Sent History (Node 6):** **Only if** Node 5 succeeds, appends the newly sent stories (identifier, title, sent timestamp) to the local JSON file using a safe write pattern (write to temporary file, then replace the target file) to prevent file corruption.
10. **Exit:** The process terminates cleanly so no resident memory or background process remains running until the next day at 5:00 AM.

---

## 8. Reliability & Production Feasibility

### 8.1 Production Feasibility

Yes — this architecture is **feasible for reliable daily local operation** because:
- It relies on mature, well-supported components (Python, LangGraph, JSON file storage, Gmail SMTP, native OS task scheduler).
- It executes as a short-lived batch job once every 24 hours rather than a continuously running service.
- There is no external database or hosting infrastructure required to operate or maintain.

### 8.2 Reliability Considerations & Failure Modes

| Failure Scenario | Impact | Handling Within Current Architecture |
|---|---|---|
| **News source temporarily unavailable or times out** | No stories fetched for that run. | Enforce request timeouts; allow bounded retries; fail cleanly without sending a broken email or updating the JSON file. |
| **Gmail SMTP authentication or network failure** | Email is not delivered. | Do not run Node 6 (history persistence) on send failure so stories remain unseen and are eligible on the next run. Surface a clear error in execution logs. |
| **Corrupted or missing local JSON file** | Deduplication fails or duplicates resend. | Create an empty history structure when the file is missing (first run). Use atomic file replacement (write temp file → rename) on updates so an interrupted write cannot leave half-written JSON. |
| **Local machine is powered off or asleep at 5:00 AM** | Scheduled run is skipped. | Configure the OS task scheduler's run-on-wake / catch-up option where supported by the host OS. Note that local execution fundamentally depends on the host machine being available. |
| **Duplicate story URLs across runs (minor URL variations)** | Same story sent twice. | Normalize URLs (e.g., trim whitespace, consistent casing for scheme/host) before comparing against the JSON history file. |
| **Malformed story content or HTML characters** | Broken email layout or rendering issues. | Validate that each selected story has a non-empty title, short summary, and valid HTTP(S) URL; escape text before embedding in HTML. |
| **Zero new stories available** | Empty or misleading email. | LangGraph conditional edge detects an empty selection and exits cleanly without sending an email. |
| **Credential leakage** | Unauthorized Gmail account access. | Store SMTP credentials exclusively in a git-ignored `.env` file (per `README.md`), never commit secrets to Git, and rotate any leaked credential immediately. |

---

## 9. Scalability

Because this agent is intentionally designed as a **simple, local, single-user daily job**, its scalability profile is well-suited to its stated purpose but has clear natural boundaries:

| Dimension | Current Capacity / Behavior | Natural Bottleneck |
|---|---|---|
| **Execution frequency** | 1 run per day at 5:00 AM (very low load). | Increasing frequency heavily would encounter news source rate limits and SMTP throttling. |
| **Stories per digest** | 5 stories per email. | Fetching/summarizing far more stories per run increases run duration and email size. |
| **Local JSON history file** | Holds thousands of sent records easily (typically a few hundred KB to a few MB over years at 5 stories/day ≈ 1,825 records/year). | Linear read/write parsing of the full file on each run; manageable for single-user daily volumes over many years, unsuitable only for high-throughput concurrent workloads. |
| **Gmail SMTP delivery** | Well within Gmail's personal/standard daily sending limits for a single daily digest. | Not designed for high-volume bulk mailing or large recipient lists. |
| **Single-machine scheduling** | Ideal for one local machine and one scheduled job. | Tied to one host machine's uptime, timezone, and local file state; not horizontally scalable without changing the specified architecture. |

*Summary:* At the specified scale (**1 run/day × 5 stories/day ≈ 1,825 stories/year**), the local JSON file, LangGraph single-run execution, Gmail SMTP, and OS task scheduler scale comfortably for multi-year personal/small-team daily use.

---

## 10. Use Cases

1. **Personal Morning News Briefing:** An individual receives a concise, deduplicated email every morning at 5:00 AM containing the top 5 news stories with short summaries and links to read further.
2. **Solo Builder / Founder Daily Catch-Up:** A builder stays informed once a day without spending time browsing multiple sites or tracking which articles were already read.
3. **Low-Cost Local Automation:** Users who want automated daily news digests running directly on their own machine using Gmail SMTP and native OS scheduling — with no cloud hosting required.
4. **Reference Agent Workflow for Alpha:** Serves as a small, clear example of a Python + LangGraph agent specified via a PR-reviewed PRD in `docs/`, demonstrating Alpha's human-in-the-loop specification and review workflow from `README.md`.

---

## 11. Open Decisions (Not Specified in Task Context)

The following items are **not specified** in the task prompt or `README.md` and should be confirmed during PR review before implementation begins:

| # | Decision Needed | Why It Matters |
|---|---|---|
| **1** | **News source / API** | Determines how Node 1 fetches stories, what rate limits apply, and whether an API key is needed in `.env`. |
| **2** | **Summarization method / model** | Determines whether summaries are generated by an LLM (and which provider) or extracted from source snippets. |
| **3** | **News topic / category / region** | Clarifies whether "top 5 news stories" means general global news or a specific category/geography. |
| **4** | **Recipient email address(es)** | Defines the target inbox(es) for Gmail SMTP delivery (kept in `.env`). |
| **5** | **Target OS & timezone** | Determines exact task scheduler configuration (`Windows Task Scheduler`, `cron`, or `launchd`) and confirms what timezone "5:00 AM" refers to. |
| **6** | **Behavior when fewer than 5 unseen stories exist** | Clarifies whether to send the available 1–4 unseen stories or skip the email. |
| **7** | **JSON history retention policy** | Clarifies whether to keep all historical entries indefinitely or prune entries older than a set window. |

---

## 12. Acceptance Criteria & Definition of Done

### 12.1 For This PRD (Current Task)
- [x] PRD document is written and placed in the `docs/` folder (`docs/daily-news-agent-prd.md`).
- [x] Preserves all stated requirements accurately without altering the task context.
- [x] Covers full architecture, tech stack (mapped by region and usefulness), end-to-end execution flow, reliability & production feasibility, scalability, and use cases.
- [x] Aligned with `README.md` vision, guiding principle, roadmap, and contribution rules.
- [x] PRD reviewed fully and revised for clarity, consistency, diagram validity, and accuracy.
- [ ] Submitted via a branch and pull request for review (no direct commits to `main`).

### 12.2 For Future Implementation (Based on This PRD)
- [ ] Python agent runs locally and uses LangGraph to orchestrate its workflow.
- [ ] Fetches the top 5 news stories per day with a short summary and source link each.
- [ ] Tracks previously sent stories in a local JSON file and skips duplicates on subsequent runs.
- [ ] Sends the digest as an HTML email via Gmail SMTP using credentials stored only in a git-ignored `.env` file.
- [ ] Runs automatically every morning at 5:00 AM via the OS task scheduler.
