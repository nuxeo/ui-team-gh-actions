# Dependabot AI triage

Weekly, cloud-only triage of open Dependabot alerts in `nuxeo/nuxeo-web-ui` and `nuxeo/nuxeo-elements`. It runs
on a GitHub-hosted runner (no laptop involved), uses Copilot for the judgement calls, and lets only
deterministic code write to Jira and Teams.

The logic lives here: the reusable workflow
[`.github/workflows/dependabot-ai-triage.yaml`](../.github/workflows/dependabot-ai-triage.yaml), the scripts in this
folder and their settings in [`config.json`](config.json). The schedule lives in `nuxeo/nuxeo-web-ui`, whose
`.github/workflows/dependabot-ai-triage.yaml` calls this workflow pinned to a commit SHA and passes the secrets. An
active repository holds the schedule because GitHub disables scheduled workflows in a public repository after 60 days
without activity, and this repository changes rarely.

## How a run works

| Step       | Script        | AI? | What it does                                                                                                                                                                                                                                                                                                                                                             |
| ---------- | ------------- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. Collect | `collect.mjs` | No  | Locks the run, reads **every** open alert (paginated, per-repository completion recorded), reads Jira tickets with their ownership property, reconciles alerts by exact lookup, and gathers lockfile/npm evidence only for alerts that are unowned or changed (a `package.json` alert uses its own lockfile, or the root one for an npm workspace).                      |
| 2. Plan    | `plan.mjs`    | Yes | Runs Copilot CLI with `planner-prompt.md`. The agent can only read the planner input files (`view`, `glob`, `grep`); no shell, network, MCP servers or credentials other than the Copilot token. Output: a JSON plan.                                                                                                                                                    |
| 3. Apply   | `apply.mjs`   | No  | Validates the plan (`lib/plan-validator.mjs`). In automatic mode it creates/extends tickets, records ownership, raises Defect Severity and the matching priority (never lowering either), moves blocked tickets On Hold and posts the Teams card. Saves state on the control issue and adds a short private report there when something changed, needs review or failed. |

Ownership is never inferred from description text. When a ticket owns alerts, the executor writes the Jira issue
property `dependabot-ai-triage-ownership` (alert numbers and fingerprints) and adds the `dependabot-ai-triage`
label. Next week, step 1 matches alerts against those records exactly, so the AI only sees new or changed alerts.
People can freely edit ticket descriptions; that never changes ownership.

The first run has no ownership records, so the planner sees every alert and is expected to **adopt** existing
tickets (record ownership without editing them) and create tickets only for uncovered work.

Blocked owners are also sent back to the planner when the upstream Jira ticket they wait for changes status, and at
least every four weeks, because publishing an upstream release does not change the GitHub alert.

### What the validator enforces

A plan is rejected, and nothing is written, unless:

- it belongs to this run and inventory snapshot, and contains only known fields;
- every alert given to the planner is owned, flagged for review, or reported as a closed-ticket mismatch exactly once;
- no group mixes repositories, and each group's severity equals the highest current GitHub severity it owns;
- no alert owned by another open ticket is claimed, and no owned alert is dropped;
- tickets that are already in progress are not extended (a new linked ticket is created instead), and closed
  tickets are never targeted;
- a ticket is never moved On Hold automatically when its work has started or it already owns actionable findings
  (checked again just before the transition);
- blocked groups use an external blocker (`no-upstream-patch` only when no major of the package has a fix, or
  `upstream-release-pending`) with upstream reference, mitigation and recheck criteria; major upgrades and
  compatibility work are not blockers;
- no ticket is created after the configured epic quarter ends.

## Where data lives

Both repositories are public, so their Actions logs and artifacts are public. The workflow uploads no artifacts and logs
only counts. Everything else is in Jira:

- **Control issue** (`controlIssue` in the config, currently WEBUI-2435, security level _Internal_, label
  `dependabot-ai-triage-control`). Holds the run lock, checkpoint and action journal as hidden issue properties
  (`dependabot-ai-triage-state`, `dependabot-ai-triage-journal`, `dependabot-ai-triage-cleared` plus its numbered
  shards for alerts already reported as closed (fixed, dismissed, or withdrawn: GitHub answers HTTP 410 for an alert
  whose advisory it retracted, and that alert is reported once as withdrawn), and one `dependabot-ai-triage-teams-card-<runId>` per run until its
  Teams delivery succeeds). Closure history is kept exactly, as per-repository ranges split across as many
  properties as needed; every property stays under Jira's 32 KB limit. A short private report comment is added only when
  a run proposes or makes a change, needs review, fails, or has more open Critical/High tickets than the Teams card
  shows; otherwise a clean week adds no comment. Each comment lists the
  sources, the counts, one line per affected ticket (with the fix, reason and acceptance criteria only for new or
  extended tickets) and anything that needs attention. Each report part, and the note that a Teams delivery failed,
  ends with a reference made of the run id and its content, so re-running the same workflow run never posts the same
  comment twice. Before storing anything, every run checks that the issue has
  exactly the configured security level (`controlSecurityLevelId`) and its label, and that it cannot be read without
  signing in; otherwise the run stops. Who the security level admits is Jira administration: confirm it covers only
  the intended group. Do not close the issue or put it under an epic.
- **Remediation tickets** carry their own ownership property.

## Configuration

| Setting                                                                                                                                                                                                                                                                      | Where                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Repositories, Jira projects, components, labels, supported branches                                                                                                                                                                                                          | `config.json`                                                                                                    |
| Control issue and its required security level id                                                                                                                                                                                                                             | `config.json` (`controlIssue`, `controlSecurityLevelId`)                                                         |
| Defect Severity field and option IDs, the Defect Category set on created tickets (`defectCategory`: Security Vulnerability), and the priority for each severity (`priorityBySeverity`, ranked by `priorityOrder`); all revalidated against Jira create metadata on every run | `config.json`                                                                                                    |
| Copilot CLI version, model, timeout                                                                                                                                                                                                                                          | `config.json` (`copilot`)                                                                                        |
| Days to fix a Critical/High ticket                                                                                                                                                                                                                                           | `config.json` (`dueDays`, 15)                                                                                    |
| Security epic and quarter                                                                                                                                                                                                                                                    | nuxeo-web-ui variables `SECURITY_EPIC`, `SECURITY_EPIC_QUARTER` (e.g. `NXENG-987`, `2026-Q4`)                    |
| Scheduled mode                                                                                                                                                                                                                                                               | nuxeo-web-ui variable `DEPENDABOT_AI_TRIAGE_MODE` (`preview` by default)                                         |
| Write approval                                                                                                                                                                                                                                                               | nuxeo-web-ui variable `DEPENDABOT_AI_TRIAGE_ALLOW_AUTOMATIC` (`true` to allow writes)                            |
| Pre-merge test ref                                                                                                                                                                                                                                                           | nuxeo-web-ui variable `DEPENDABOT_AI_TRIAGE_APPROVED_REF` (e.g. `refs/heads/<branch>`), optional                 |
| Schedule                                                                                                                                                                                                                                                                     | nuxeo-web-ui caller `cron` with `timezone` (Monday 13:00 Asia/Kolkata); one-time runs via **Run workflow** there |

Secrets are stored in nuxeo-web-ui and passed by name (never `secrets: inherit`), so this workflow receives only these:
`DEPENDABOT_TRIAGE_GITHUB_TOKEN` (reads alerts and lockfiles; read-only Dependabot alerts and contents access to both
repositories is enough), `DEPENDABOT_TRIAGE_JIRA_EMAIL` and `DEPENDABOT_TRIAGE_TOKEN` (Jira; an Atlassian service
account's scoped API token with `read:jira-work` and `write:jira-work`, called through `jiraApiBase` in `config.json`,
the `https://api.atlassian.com/ex/jira/<cloudId>` gateway that scoped tokens require),
`DEPENDABOT_TEAMS_WEBHOOK_URL` (dedicated Teams webhook), `DEPENDABOT_TRIAGE_COPILOT_TOKEN` (fine-grained personal
access token with only the **Copilot Requests** account permission). Each step receives only the secrets it needs;
the Copilot step receives only the Copilot token. The `vars` and `github` contexts are the caller's, so variables are
set in nuxeo-web-ui as well.

### Quarterly epic change

Update `SECURITY_EPIC` and `SECURITY_EPIC_QUARTER` when the new epic exists. Nothing else changes: ownership lives on
the tickets and the checkpoint on the control issue, so existing coverage is kept and no ticket is duplicated. Owned
tickets under older epics are still found through the `dependabot-ai-triage` label. When the quarter has ended and
the variables were not updated, the run still reconciles and reports, but refuses to create tickets and says so.

## Modes

- **preview** (default): collects, plans and validates, then posts the proposed plan to the control issue. No ticket
  changes and no Teams message.
- **automatic**: requires `DEPENDABOT_AI_TRIAGE_ALLOW_AUTOMATIC=true` and the default branch (or the approved ref).
  Applies the plan, then posts the Teams card. Every Jira/Teams write is reserved in the journal before it is made.
  Each target is re-read just before it is changed; a ticket closed, started or re-owned since collection is left
  alone and reported. Before a new ticket is created, ownership and matching tickets are re-read, so work recorded
  while the planner ran is never duplicated. Label and severity changes, the scope comment, the "severity raised"
  comment, the On Hold transition and its reason comment are separate journal steps, so a retry repeats only the
  unfinished ones. Each severity explanation carries a marker naming the step that made the change, so neither a
  retry nor a later run posts it twice. A "Reason for On Hold" comment is posted once, when this automation creates a
  ticket On Hold; adopting or extending a ticket, a changed blocker or a re-run adds no new reason, and the current
  blocker is recorded in the ownership property instead.

  The Teams card always has the same layout: the run time; "scan incomplete" with the failures if the scan was not
  complete; the findings result (new findings by severity, plus "N Critical/High findings need attention" when there
  are any, or "No new untriaged Dependabot findings were identified." — never stated for an incomplete scan); the
  number of open alerts and how many were already tracked; a **Tickets created** table (ticket, severity, status:
  "Open", "On Hold (no patch)", "On Hold (waiting on upstream)", or "Blocked, not On Hold (…)" when the hold failed);
  a **Tickets updated** table (ticket, severity and what changed: "N alerts added", "Scope extended", "Patch now
  available", "Update posted", "Now tracked", "Put On Hold" / "put On Hold", "Severity raised from X" or "Severity
  set"); items needing review; the **Open Critical / High tickets** table (below); and the repositories, full report
  link and run id. A ticket changed by this run is listed once among the changes; the open Critical/High table is
  the standing list, so a changed Critical/High ticket also appears there. Tables show at most 10 rows; the rest are
  in the full report. A card that is too large drops whole sections from the end, never the header or the open
  Critical/High table.

  **Fix deadlines.** Every Critical/High ticket this automation tracks that is not Done (Open, In Progress, On Hold
  or any other open status) is due `dueDays` (15) calendar days, in the configured timezone, after its start date:
  the ticket's creation date, or the latest day this automation raised it into Critical/High. A raise's date is saved
  in the run state (`dueFrom`) as soon as the raise is verified, including a raise an interrupted run made and the
  next run recovers; a raise from High to Critical does not restart the clock. Days left are recomputed every run. New Critical/High
  tickets state "Fix due by …" in their description, and a raise into Critical/High states it in its "severity
  raised" comment. The Teams card lists these tickets last with their status, due date and days left, overdue first;
  the private report has the full list with repository, open alerts and start date, and is also posted when the
  card cannot show the whole list. Jira's own Due date field is not used: it is not on the Bug screens of the
  configured projects.

  Follow-up writes (links to related tickets, the On Hold reason of a created ticket, the "severity raised" explanation) are owed by the
  action that needs them and are never lost: one that fails, or that a stopped run never reached, is replayed by later
  runs from the journal until it succeeds, and the ticket's ownership waits for it. A follow-up that fails permanently
  (a client error other than timeout or rate limit) or five times is given up and reported once, so it can be added by
  hand; a failing follow-up never stops the rest of the week's plan.

  The ownership property is written **last**, after the scope, severity and On Hold changes are verified, so an
  interrupted run leaves those alerts unowned and they are simply planned again. A write whose outcome is unknown
  (timeout, 5xx, or a failed check after the write was sent) stops further writes and is never blindly repeated; the
  next automatic run reconciles it from Jira before writing anything (whether the ticket exists, the link exists, the
  ticket is On Hold, has the owned label and the raised severity and priority, the ownership property carries that
  exact write's id, or the comment with that marker is present). Preview only reports it. A Teams post whose delivery
  is unknown is not resent, and no Teams message is sent when the private journal is unavailable; Teams records and
  their stored cards are kept for the 30-day re-run window. The Teams card is trimmed to a fixed byte budget; omitted
  lines are in the full report. Re-running the same workflow run does not repeat completed writes.

  `test/failure-matrix.test.mjs` interrupts every Jira write of a representative run in turn (definite error, unknown
  outcome before or after the write, runner stopped before or after it) and checks that retries reach the
  uninterrupted result, that ownership is never recorded before a ticket's required writes, that the next run
  finishes owed follow-ups, and that a later run re-planning the same tickets repeats no comment.

The checkpoint advances only after a complete automatic run. Collection, planning, validation or write failures make
the run incomplete: the report and (in automatic mode) the Teams card say "scan incomplete" and name the failure;
nothing claims a clean scan.

## Enabling the weekly run

1. Merge this folder and the reusable workflow here.
2. In nuxeo-web-ui, pin the caller on both supported dev branches (`develop-2025` and `develop-2023`) to the merged
   commit SHA of this repository. GitHub runs scheduled workflows only from the default branch, so there is exactly
   one weekly scheduler (today `develop-2023`); keeping the caller on every dev branch means the schedule continues
   when the default branch moves to a newer LTS line. Keep both callers on the same SHA.
3. Run **Run workflow** in nuxeo-web-ui with `preview`, review the report on the control issue.
4. Set `DEPENDABOT_AI_TRIAGE_ALLOW_AUTOMATIC=true` and `DEPENDABOT_AI_TRIAGE_MODE=automatic` in nuxeo-web-ui.

A change to the logic takes effect only when the callers are moved to a new SHA, which is itself a reviewed change.

## Pre-merge testing

A caller can be pinned to the head commit of a pull request here, and the nuxeo-web-ui caller can be dispatched from
its branch through the API before it is on the default branch:

```sh
gh api -X POST repos/nuxeo/nuxeo-web-ui/actions/workflows/410170056/dispatches \
  -f ref=<branch> -f 'inputs[mode]=preview'
```

Automatic mode from a branch also needs `DEPENDABOT_AI_TRIAGE_APPROVED_REF=refs/heads/<branch>` in nuxeo-web-ui.

## Development

```sh
npm test --prefix dependabot-ai-triage
```

No npm dependencies: Node 22+ built-ins only. `collect()` and `apply()` accept injected clients, which the tests
use with an in-memory Jira.
