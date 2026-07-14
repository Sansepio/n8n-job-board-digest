# Job Board Digest

An n8n workflow that checks job boards every morning, records new openings in a Google Sheet, and emails you a digest of **only the ones you haven't seen before**.

It runs unattended. The interesting part isn't the API call — it's that a daily job which appends to a spreadsheet and sends email has to be safe to re-run, safe to fail halfway, and safe to feed untrusted third-party text into an inbox. That's most of what the workflow is doing.

---

## What it does

Every day at 07:00:

1. **Reads the sheet** to learn which job IDs are already known.
2. **Runs three searches** against the [JSearch API](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch) (RapidAPI), one HTTP request per query.
3. **Normalizes and deduplicates** the results — against both the batch and the sheet.
4. **Appends only the new rows** to the sheet, each with `Status = Pending`.
5. **Builds and sends** an HTML digest of those new jobs.

If nothing new turned up, no email is sent.

```
Schedule (07:00)
      ↓
Read Existing Jobs ──── Google Sheets
      ↓
Define Searches ─────── 3 queries → 3 items
      ↓
Fetch Jobs ──────────── JSearch API (retries 3×, continues on failure)
      ↓
Normalize & Deduplicate ─ fails closed if the sheet is unreadable
      ↓                    (returns nothing if there are no new jobs)
Append New Jobs ─────── Google Sheets
      ↓
Build Digest Email ──── HTML, escaped
      ↓
Send Digest Email ───── Gmail
```

---

## Design decisions

**Deduplication fails closed.** The workflow only knows a job is "new" by comparing it against IDs already in the sheet. If that read fails, the safe-looking move — carry on with an empty set — is the destructive one: every job looks new, the entire sheet gets re-appended, and you get emailed dozens of openings you've already dismissed. So a failed read throws instead of proceeding. A loud failure beats a corrupted sheet.

**The API fetch fails open.** The opposite call, for the opposite reason. A failed search means *fewer* jobs in today's digest, never duplicated ones — so the node retries three times and then lets the run continue with whatever the other queries returned. A partial digest is better than no digest.

**Nothing new means no email.** An empty digest trains you to ignore the digest.

**Appends, never updates.** `Status` is a column you're meant to edit by hand (`Pending` → `Applied` / `Rejected`). Because rows are only ever appended and known IDs are filtered out beforehand, the workflow can never overwrite a decision you made.

**Third-party text is escaped.** Job titles, company names and descriptions come from employer-submitted listings and go straight into an HTML email. They're HTML-escaped, and descriptions are stripped of tags and truncated.

**The email is table-based HTML.** Inline styles, `role="presentation"` tables, no flexbox. It's the only layout Outlook renders reliably.

**No Loop Over Items nodes.** `Define Searches` returns one item per query and the HTTP node fans out naturally, which keeps the graph flat and the run readable.

---

## Setup

### 1. Create the Google Sheet

Create a spreadsheet whose first tab is named `Sheet1`, with exactly this header row:

| Job_ID | Title | Company | Location | Type | URL | Posted_Date | Status |
| ------ | ----- | ------- | -------- | ---- | --- | ----------- | ------ |

Column names must match — they're the mapping keys the workflow appends with.

### 2. Get a JSearch API key

Subscribe to [JSearch on RapidAPI](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch). The free tier is enough for a daily run. Copy your RapidAPI key.

### 3. Import the workflow

In n8n: **Workflows → Import from File →** `workflow.json`.

### 4. Fill in the placeholders

The workflow ships sanitized, so four things need your values:

| Where | Placeholder | Replace with |
| --- | --- | --- |
| `Read Existing Jobs` → Document | `YOUR_GOOGLE_SHEET_ID` | Your sheet ID |
| `Append New Jobs` → Document | `YOUR_GOOGLE_SHEET_ID` | Your sheet ID |
| `Build Digest Email` → `sheetUrl` in the code | `YOUR_GOOGLE_SHEET_ID` | Your sheet ID |
| `Send Digest Email` → To | `your-email@example.com` | Your email |

The sheet ID is the long string in its URL: `docs.google.com/spreadsheets/d/`**`<THIS>`**`/edit`.

### 5. Connect the credentials

No credentials are bundled with the workflow. Create and select these three in n8n:

| Node | Credential type | Notes |
| --- | --- | --- |
| `Read Existing Jobs`, `Append New Jobs` | Google Sheets OAuth2 | |
| `Fetch Jobs from JSearch` | Header Auth (generic) | Name: `X-RapidAPI-Key` · Value: your RapidAPI key |
| `Send Digest Email` | Gmail OAuth2 | |

### 6. Test, then activate

Run it once manually with **Execute Workflow** and confirm rows land in the sheet and the email arrives. Then toggle the workflow to **Active** — the 07:00 schedule only fires while it's active.

---

## Customizing

**Different roles.** Edit the `queries` array in `Define Searches`. Each string is one search, and each search is one API call — mind your rate limit.

```js
const queries = [
  'Full Stack .NET Developer',
  '.NET Backend Developer',
  'C# Developer',
];
```

**Different filters.** The query parameters on `Fetch Jobs from JSearch` control the search: `date_posted` (`today`, `3days`, `week`, `month`), `remote_jobs_only`, and `num_pages`.

**Different schedule.** `Every Morning at 7` → change `triggerAtHour`.

---

## Notes

- **Credentials live in n8n, never in this file.** The workflow references credential *types*, not keys. Keep it that way — don't commit an export taken from a configured instance without stripping the `credentials` blocks and your sheet ID out of it first.
- The `Read Existing Jobs` node loads the whole sheet on every run. At a few thousand rows that's fine; well past that, archive old rows or switch to a real datastore.
