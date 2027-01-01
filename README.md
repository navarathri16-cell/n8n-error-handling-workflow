# n8n Error Handling Workflow

An n8n error handler that catches failures from other workflows, grades how serious they are, logs them to Google Sheets, sends an alert email and retries temporary errors.

## How it works

```mermaid
flowchart TD
    A[Connected workflow fails] --> B[Error Trigger]
    B --> C[Get details + set severity]
    C --> D[Log to Google Sheet]
    D -->|Fails| E[Save to backup table]
    D --> F[Email the alert]
    E --> F
    F -->|Fails| G[Alert on Slack]
    G -->|Fails| H[Watchdog reports it]
    F --> I{Temporary and on retry list?}
    G --> I
    I -->|No| J[Stays Open]
    I -->|Yes| K[Wait, then run again, up to 3 times]
    K --> L[Update log + email result]
```

## Workflows

| File | What it does |
|---|---|
| `workflows/global-error-handler.json` | Main workflow: grades, logs, alerts and retries |
| `workflows/error-handler-watchdog.json` | Emails you if the error handler itself fails |
| `workflows/error-summary-report.json` | Emails a report daily at 9:00 AM and Mondays at 9:15 AM IST |
| `workflows/error-test-fail-on-purpose.json` | Fails in five different ways for testing |
| `workflows/setup-error-log-sheet.json` | Creates the log and dashboard spreadsheet, run once |

## Features

- Logs the timestamp, workflow name, failed node, error message, execution ID and status of every error
- Adds a severity: Critical, Warning or Info
- Alert email includes the likely fix and a link to the failed run
- Retries temporary errors after 15, 30 and 45 seconds, then updates the same log row
- Dashboard tab with a 14-day trend, severity counts and the workflows that fail most
- Backups at each step, so the handler does not fail silently

## Severity levels

| Severity | Error types | Retried? |
|---|---|---|
| Critical | Login or permission, quota or billing, out of memory, code or setup bug | No |
| Warning | Rate limit, timeout or network, service down | Yes, if the workflow is on the retry list |
| Warning | Anything not recognised | No |
| Info | Bad or missing data | No |

If every retry fails, the error is raised to Critical.

## Setup

1. Import `setup-error-log-sheet.json`, pick your Google Sheets credential and run it once. It creates the **n8n Error Log** spreadsheet.
2. In n8n, create a data table named **Error Log Backup** with these text columns: `loggedAt`, `workflowName`, `failedNode`, `errorMessage`, `executionId`, `severity`, `errorType`, `sheetProblem`.
3. In the other JSON files, replace these placeholders, then import them:

   | Placeholder | Replace with |
   |---|---|
   | `YOUR_SPREADSHEET_ID` | ID from the spreadsheet's web address |
   | `YOUR_DATA_TABLE_ID` | ID of the backup data table |
   | `YOUR-N8N-URL` | Your n8n address, without `https://` |
   | `you@example.com` | Email address for alerts |
   | `#your-alerts-channel` | Slack channel for backup alerts |

4. Pick your credentials in the Google Sheets, Gmail and Slack nodes.
5. Publish **Error Handler Watchdog**. Then open **Global Error Handler**, set **Settings > Error workflow** to the watchdog, and publish it.
6. In the summary report, the test workflow and any workflow you want covered, set **Settings > Error workflow** to **Global Error Handler**, then publish.

### Turn on auto-retry for a workflow

Retry is off by default, because running a whole workflow again can send the same email twice.

1. Add a **When Executed by Another Workflow** trigger (Accept all data) to the workflow and publish it.
2. Add the workflow's ID to `retryWorkflowIds` in the handler's "Settings (edit here)" node, then publish the handler.

To test retries, do step 2 for the test workflow. It already has the trigger.

## Try it

Publish the test workflow, then open this address in a browser:

```text
https://YOUR-N8N-URL/webhook/error-test?type=recovers
```

Swap `recovers` for `down`, `login`, `bug` or `data`. Unpublish the workflow when you finish, because anyone with the address can trigger it.

n8n only calls an error workflow for live runs, not for test runs in the editor.

## Test results

| Test | Result |
|---|---|
| `recovers`: API down once | Warning, fixed on the first retry |
| `down`: API stays down | Warning, raised to Critical after 3 retries |
| `login`: login rejected | Critical, logged and emailed |
| `bug`: broken code | Critical, logged and emailed |
| `data`: missing field | Info, logged and emailed |
| Five errors at the same moment | All five logged |
| Sheet, email and Slack broken on purpose | Saved to the backup table, watchdog email sent |
| Daily and weekly reports | Both emails sent (run by hand) |

Not tested yet: a successful Slack alert, because the Slack account needed reconnecting.

## Screenshots

Error log in Google Sheets, with the status, severity and retry count of each test error:

![Google Sheet with nine logged errors: three resolved by retry, one retry failed and five open](screenshots/error-log-sheet.png)

Email sent after the `recovers` test fixed itself on the first retry:

![Email titled "Fixed by itself", showing the failed node, 1 retry used and the original execution ID](screenshots/retry-success-email.png)

## Built with

n8n, Google Sheets, Gmail and Slack
