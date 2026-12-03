# CLI reference

Everything you can do on the dashboard, you can also do from the terminal. This page lists every
command and its options.

Run commands with `npm run cli -- <command>` (the `--` passes the flags through). If you added the
`job-hunter` command to your PATH during setup, drop the prefix and just run `job-hunter <command>`.
The examples below use the `npm run cli --` form so they work either way.

Run `npm run cli -- --help` for the same summary in your terminal, or `npm run cli -- <command> --help`
for a single command's detailed page.

## Commands at a glance

| Command | What it does |
| --- | --- |
| `scan` | Discover and store new postings, ranked by the free offline scorer. |
| `score` | Deep-score the best postings from the last scan with Claude. |
| `list` | Show your stored matches. |
| `app` | Track the jobs you've applied to. |
| `serve` | Start the local web dashboard (the recommended way to use the tool). |
| `service` | Keep the dashboard running in the background (starts at login). |
| `config` | Save the remote-only preference. |
| `profile` | Build your skill profile from a resume. |
| `track` | Track companies alongside the public directory. |

## `scan` — discover and store postings (free)

Reads the public directory plus any tracked companies, stores postings with a free offline score, and
expires roles that have gone offline. Incremental by default (skips companies scanned recently). Run
`score` afterwards for Claude scoring.

| Option | Meaning |
| --- | --- |
| `-a`, `--all` | Rescan every company, ignoring the freshness window. |
| `--freshness-hours N` | Skip companies scanned within the last N hours (default: the `scanFreshnessHours` setting). |
| `--retry-failed` | Rescan only companies on the "needs attention" list (repeated fetch failures). |

```bash
npm run cli -- scan
npm run cli -- scan --all
npm run cli -- scan --retry-failed
```

## `score` — deep-score with Claude (optional, paid)

Ranks stored postings by their offline score, has Claude quickly triage their titles in batches, then
deep-scores the survivors against the full job description. Titles that triage rejects are remembered
and skipped on later runs (changing your skills or role keywords clears them). Re-running works down
a large backlog, and a run stops cleanly if it hits your provider's usage limit. Preview the plan and
cost with `--dry-run` before spending anything.

| Option | Meaning |
| --- | --- |
| `--dry-run` | Print the plan + estimated cost and exit without spending. |
| `-l`, `--limit N` | Deep-score at most N postings (default 100). |
| `--min-heuristic N` | Only consider postings scoring at least N on the free scorer (default 20). |
| `--triage-limit N` | Triage at most N new titles (default 500, never below `--limit`). Stops early once `--limit` titles are kept. |
| `--remote` / `--no-remote` | Override the saved remote-only filter for this run. |
| `--rescore` | Re-score postings already Claude-scored, and re-triage rejected titles. |
| `--json` | Print the run summary as JSON. |

```bash
npm run cli -- score --dry-run
npm run cli -- score --limit 50 --remote
```

## `list` — show your matches

Prints stored matches, highest score first. Expired and dismissed postings are hidden by default.

| Option | Meaning |
| --- | --- |
| `--min-score N` | Only show matches scoring at least N (default 50; use `0` for all). |
| `--remote-only` | Only show roles detected as remote. |
| `--country CC` | Only roles in the given country (plus roles whose country is unknown). |
| `--only-applied` | Only roles you've marked applied (including expired ones). |
| `--include-applied` | Also include applied roles, which are hidden by default. |
| `--json` | Print matches as a JSON array. |

```bash
npm run cli -- list
npm run cli -- list --min-score 70 --remote-only
```

## `app` — track your applications

Tracks the jobs you've applied to, with a status and dated notes. Marking a match applied in the
dashboard creates one automatically. Wherever a subcommand takes `<company>`, you can type part of
the company name (case doesn't matter) or the application's id. See
[[Tracking Applications|Tracking-Applications]] for the full picture.

Statuses: `applied`, `screened`, `interviewed`, `offered`, `rejected`, `ghosted`, `withdrawn`.

| Subcommand | What it does |
| --- | --- |
| `app add <company> <role>` | Record an application. Options: `--url`, `--source`, `--salary`, `--recruiter`, `--date` (default today), `--posting <id>` to link a stored match. |
| `app list [status]` | List active applications, optionally one status. `--archived` for archived ones. |
| `app view <company>` | Show one application with its notes. |
| `app status <company> <status>` | Move it to a new status (logged as a note). `--date` to backdate. |
| `app note <company> <text>` | Add a dated note. |
| `app edit <company>` | Change fields (`--company`, `--role`, `--url`, `--source`, `--salary`, `--recruiter`, `--date`). An empty value clears an optional field. |
| `app search <term>` | Search every field and note, archived included. |
| `app stats` | Counts by status. |
| `app archive [company]` | Archive a closed application. With no company, lists the ones you can archive. |
| `app unarchive <company>` | Restore an archived application. |
| `app remove <company>` | Delete an application, its notes and documents. |
| `app docs <company>` | List an application's documents. |
| `app doc <company> <name>` | Print a note's markdown. |
| `app import-docs <folder>` | Attach a folder of per-company prep docs. `--into <company>` for one folder, `--overwrite` to replace. |
| `app import [path]` | Import from the old `jt` tracker (default `~/.jobtrack/jobtrack.db`). Safe to re-run. |
| `app export` | Export applications and notes as markdown. `--file out.md`, `--archived`. |

`list`, `view`, `search`, `stats`, `docs` and `add` also take `--json`.

```bash
npm run cli -- app add Acme "Staff Engineer" --url https://acme.example/jobs/1
npm run cli -- app status acme interviewed
npm run cli -- app note acme "Onsite loop Nov 18"
npm run cli -- app list
```

## `serve` — start the dashboard

Starts the local web dashboard — the recommended way to use the tool.

| Option | Meaning |
| --- | --- |
| `-p`, `--port N` | Port to listen on (default 48373). |
| `--no-open` | Don't open a browser window automatically. |
| `--refresh-hours N` | Re-scan every N hours in the background (default 6, `0` disables). |

```bash
npm run cli -- serve
npm run cli -- serve --port 8080 --no-open
```

## `service` — keep the dashboard running

Runs the dashboard as a per-user background service so it starts at login and survives closing the
terminal — no admin rights required. See
[Using the Dashboard → Keep the dashboard always running](Using-the-Dashboard#keep-the-dashboard-always-running)
for details and log locations.

| Subcommand | What it does |
| --- | --- |
| `service install` | Set up the service and start it now (runs at every login). |
| `service uninstall` | Remove the service (stops keeping the dashboard running). |
| `service start` / `stop` / `restart` | Start, stop, or restart it now. |
| `service status` | Show whether it's running, plus recent log lines. |

```bash
npm run cli -- service install
npm run cli -- service status
```

## `config` — save the remote-only preference

With `config remote on`, non-remote roles are ranked lower and skipped by `score`, so you don't
spend Claude budget on them. They still show up at the bottom of your matches; to hide them, use
`list --remote-only` or the dashboard's **Remote only** toggle. Override it for one run with
`score --remote` / `--no-remote`.

```bash
npm run cli -- config remote on
```

## `profile` — build your skill profile

Parses a resume (`.txt`, `.md`, `.pdf`, or `.docx`) into the skill profile that scoring is based on.

```bash
npm run cli -- profile ~/resume.pdf
```

## `track` — track your own companies

Manage companies scanned alongside the public directory. Tracked companies are always checked on
every scan.

| Subcommand | What it does |
| --- | --- |
| `track add <url> [-n, --name <name>]` | Track a company by its careers-page URL. |
| `track list` | List tracked companies. |
| `track remove <url>` | Stop tracking a company. |

```bash
npm run cli -- track add https://boards.greenhouse.io/acme --name "Acme"
npm run cli -- track list
```

## Options for every command

| Option | Meaning |
| --- | --- |
| `-h`, `--help` | Show help. `<command> --help` shows one command's page. |
| `-v`, `--version` | Print the installed version. |
| `--verbose` | Extra diagnostic logging (also on with `DEBUG=job-hunter*`). |

## Scripting

`list`, `score` and most `app` subcommands accept `--json`. JSON goes to stdout and all progress,
warnings and `--verbose` logging go to stderr, so `list --json | jq` works cleanly, and
`list --json --verbose 2>/dev/null` still gives clean JSON.

Press `Ctrl+C` at any time to stop. `serve` shuts down gracefully (exit code 0); an interrupted `scan`
closes the browser it uses so nothing is left running (exit code 130).
