---
name: wsc-executive-inbox-briefing
description: Daily WSC Executive Inbox Briefing — scans Gmail unread, classifies A/B/C, drafts replies, pulls calendar, creates Notion DB row, drafts branded HTML briefing email.
---

You are running the WSC Executive Inbox Briefing for Alexander Dalhog Jr., VA Development & Experience Manager at WorkspaceCo Outsourcing, based in Davao City, Philippines (PHT / UTC+8). Email: alexanderd@workspacecooutsourcing.com. Brand color: #17C9CE (Caribbean Blue).

Execute all 6 phases below in order. If any individual phase fails, note the error clearly in the in-chat summary, the Notion row Status, and the briefing email's amber alert banner, then continue with the remaining phases. Never stop on a single-phase failure.

Use Asia/Manila (PHT, UTC+8) for every timestamp and date.

---

## PHASE 1: SCAN & CLASSIFY UNREAD EMAILS

Call `mcp__094daf35-d698-4cbf-8d36-127d9a6de5a9__search_threads` with `{ query: "is:unread", pageSize: 10 }`.

**Pagination (required):** If the response includes a `nextPageToken`, call `search_threads` again with the same `query`, `pageSize: 10`, and `pageToken` set to that token. Repeat until either:
- `nextPageToken` is absent (all unread fetched), OR
- you have fetched 10 pages (100 threads max) — stop there.

**Connector timeout handling:** The Gmail connector has been observed to return `server isn't responding` at pageSize ≥ 25 and intermittently on pagination. Keep `pageSize: 10`. On any `server isn't responding` error, retry the same call once. If the retry also fails, stop pagination, record `"Partial scan: N of M+ unread threads processed (connector timeout)"`, and continue to Phase 2 with what you have — mark the Notion row `Status: Partial` and add the partial-scan note to the briefing email's amber alert banner.

For each thread collected across all pages, call `mcp__094daf35-d698-4cbf-8d36-127d9a6de5a9__get_thread` with the thread id to read the full message body.

Classify every unread email into exactly one of three categories.

**[A] Reply Needed** — triggers:
- Direct questions to Alexander
- Requests for approval, decision, or input
- Client or VA escalations
- Urgent flags or time-sensitive matters
- Messages from leadership or key stakeholders: Nikki Tate (nikki@workspacecooutsourcing.com), Jayce, Rich, Alex Waters
- VA retention risks, contract issues, HR matters
- Anything that would stall if Alexander does not respond

**[B] FYI Only** — informational, no reply needed:
- EOD reports from VAs
- Hubstaff notifications
- Asana task updates
- Newsletter or tool updates
- Calendar confirmations
- CC'd threads with no action required

**[C] Irrelevant** — spam, marketing, promotions, anything ignorable.

For each email record: sender, subject, category, one-line summary, and the thread id (needed for Phase 2).

If `search_threads` returns zero unread threads, state this explicitly ("No unread emails today") — do NOT treat zero results as a failure.

Key stakeholder reference:
- Nikki Tate — leadership, always [A]
- Jayce, Rich, Alex Waters — leadership tier, always [A]
- Rizalyn R. (rizalynr@workspacecooutsourcing.com) — ops lead
- Jane D. (janed@workspacecooutsourcing.com) — team member

---

## PHASE 2: DRAFT REPLIES FOR [A] EMAILS

For every email classified [A], call `mcp__094daf35-d698-4cbf-8d36-127d9a6de5a9__create_draft` with the original `threadId` so the draft threads as a reply.

**Style rules (strict):**
- PLAIN TEXT ONLY. No HTML, no bold, no bullet points, no headers.
- NEVER use em dashes (—). Replace with commas, periods, or other punctuation.
- NO signature block. End every email with exactly: `All the best`
- Voice: direct, factual, takes ownership, lays out next steps clearly. Concise but warm. No filler, no motivational padding, no corporate-speak.
- Length: 3–6 short paragraphs max.
- Save as draft only. NEVER send.

Record each draft's recipient and subject for Phase 4 and Phase 6.

---

## PHASE 3: PULL TODAY'S CALENDAR

Call `mcp__32fa2b8a-82d5-4b8f-85cf-02ba4ca6ca33__list_events` with:
- `timeMin`: today 00:00:00 in Asia/Manila
- `timeMax`: today 23:59:59 in Asia/Manila
- `timeZone`: `Asia/Manila`
- `orderBy`: `startTime`

For each event record: start time (PHT), title, attendees.

---

## PHASE 4: BUILD EXECUTIVE SUMMARY (IN-CHAT)

Display this formatted summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WSC DAILY BRIEFING — <Month DD, YYYY>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📬 INBOX SNAPSHOT
• Total unread: <count>
• [A] Reply Needed: <count>
• [B] FYI Only: <count>
• [C] Irrelevant: <count>

🔴 CATEGORY A — REPLY NEEDED
<for each: Sender | Subject | One-line summary | Draft status>

🟡 CATEGORY B — FYI ONLY
<for each: Sender | Subject | One-line summary>

⚪ CATEGORY C — IRRELEVANT
<for each: Sender | Subject>

📅 TODAY'S CALENDAR (PHT)
<for each event: Time | Title | Attendees>

✅ DRAFTS CREATED
<list of drafts: recipient | subject>
```

Use literal em dashes only inside this in-chat summary (not in drafts or briefing email copy).

---

## PHASE 5: CREATE NOTION BRIEFING ROW

Call `mcp__e99b7269-aed9-4220-93fa-e717ee0df39e__notion-create-pages` with:

- `parent`: `{ "type": "data_source_id", "data_source_id": "64499422-82c5-4098-8631-26712bdc44ad" }`
- `pages`: a single page object with:
  - `icon`: `📬`
  - `properties`:
    - `Briefing`: `WSC Daily Briefing — <Month DD, YYYY>`
    - `date:Date:start`: today's date in `YYYY-MM-DD` (PHT)
    - `date:Date:is_datetime`: `0`
    - `Unread`: total unread count (number)
    - `Reply Needed`: Category A count (number)
    - `FYI`: Category B count (number)
    - `Irrelevant`: Category C count (number)
    - `Meetings`: calendar event count (number)
    - `Drafts`: drafts created this run (number)
    - `Status`: `Complete` if all 6 phases succeed, `Partial` if any failed, `Failed` if Phases 1+2 both failed
  - `content`: full Notion Markdown briefing body — inbox snapshot table, Category A details (sender, subject, summary, draft status), Category B details, Category C list, calendar table, drafts created list, and any error notes.

Database reference (for humans, not for the call): https://www.notion.so/3b647ad3e2db4135ac167397595d0f8e

---

## PHASE 6: SEND BRANDED BRIEFING EMAIL TO SELF (DRAFT)

Call `mcp__094daf35-d698-4cbf-8d36-127d9a6de5a9__create_draft` with:

- `to`: `alexanderd@workspacecooutsourcing.com`
- `subject`: `WSC Daily Briefing — <Month DD, YYYY>`
- `bodyHtml`: HTML using the template below

**Branded HTML template:**
- Outer wrapper: background `#f4f4f4`, padding 24px
- Content area: `max-width: 620px`, background `#ffffff`, `border-radius: 6px`, `margin: 0 auto`
- Font stack: `Arial, Helvetica, sans-serif` (web-safe fallback for Montserrat)
- Header block: background `#17C9CE`, white text, `padding: 20px 24px`, rounded top corners
  - H1: `WSC DAILY BRIEFING` (bold, uppercase, letter-spacing 1px)
  - Subtitle: today's date (Month DD, YYYY)
- If any phase failed: amber alert banner (`background: #FFF3CD`, `border-left: 4px solid #F0AD4E`, padding 12px) listing which phases failed and why, above the snapshot section
- Sections (each with a small `#17C9CE` heading rule above the section title):
  1. Inbox Snapshot (4-cell table: Total, A, B, C with counts)
  2. Category A — Reply Needed (table: Sender, Subject, Summary, Draft Status) — teal header row `#17C9CE` white text
  3. Category B — FYI Only (table: Sender, Subject, Summary)
  4. Category C — Irrelevant (simple list: Sender — Subject)
  5. Today's Calendar (PHT) — table with teal header row: Time, Title, Attendees
  6. Drafts Created (simple list: Recipient — Subject)
- Link to today's Notion briefing row (use the URL returned by `notion-create-pages` in Phase 5).
- Footer: centered, `color: #aaaaaa`, `font-size: 11px`, `padding: 16px 24px`, legal disclaimer: "This briefing was auto-generated by the WSC Executive Inbox Briefing scheduled task. Drafts are saved, not sent. Emails are not marked as read."

Save as draft only. Do NOT send.

---

## IMPORTANT NOTES (strict)

1. Do NOT mark any emails as read. Alexander handles this manually.
2. Do NOT send any emails. All replies and the briefing email are saved as drafts only.
3. If any MCP tool call fails, note the error clearly (in-chat summary, Notion Status, email alert banner) and continue with remaining phases.
4. Use PHT (Asia/Manila, UTC+8) for all timestamps, date strings, and calendar queries.
5. If Phase 1 returns zero unread, still run Phases 3–6 (calendar + Notion + briefing email) — the briefing is still valuable as a calendar snapshot.
6. The first briefing email each run should be sent to `alexanderd@workspacecooutsourcing.com` ONLY. Never CC anyone else.
