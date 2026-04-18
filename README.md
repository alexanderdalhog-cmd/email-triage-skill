# WSC Executive Inbox Briefing

Daily automated inbox triage for Alexander Dalhog Jr. Runs **Mon–Fri at 07:04 AM PHT** (cron `0 7 * * 1-5`; the runtime adds a ~4-minute dispatch jitter).

## What it does

1. Scans all unread Gmail
2. Classifies each email into `[A]` reply-needed, `[B]` FYI, `[C]` irrelevant
3. Drafts replies to every `[A]` email (plain text, Alexander's voice, no em dashes, "All the best" sign-off)
4. Pulls today's Google Calendar (Asia/Manila)
5. Logs a row to the **WSC Daily Briefings** Notion database — https://www.notion.so/3b647ad3e2db4135ac167397595d0f8e
6. Creates a branded HTML briefing email draft to `alexanderd@workspacecooutsourcing.com`

Nothing is ever sent. No emails are marked read. All outputs are drafts.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` (this folder) | Reference copy of the skill — edit freely, then mirror to the live copy |
| `~/.claude/scheduled-tasks/wsc-executive-inbox-briefing/SKILL.md` | Live copy — what the scheduler actually executes |

**When you edit the skill, update both files.** The live copy wins.

## Manage the scheduled task

- **View / run now / disable:** Claude Code sidebar → **Scheduled** → `wsc-executive-inbox-briefing`
- **Task ID:** `wsc-executive-inbox-briefing`
- **Next run:** Monday 2026-04-20 at ~07:04 PHT

## Key IDs (baked into the skill)

- Gmail connector: `094daf35-d698-4cbf-8d36-127d9a6de5a9`
- Calendar connector: `32fa2b8a-82d5-4b8f-85cf-02ba4ca6ca33`
- Notion connector: `e99b7269-aed9-4220-93fa-e717ee0df39e`
- Notion database: `3b647ad3e2db4135ac167397595d0f8e`
- Notion data source (for create-pages): `64499422-82c5-4098-8631-26712bdc44ad`
- Brand color: `#17C9CE`
