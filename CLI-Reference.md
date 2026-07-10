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
| `serve` | Start the local web dashboard (the recommended way to use the tool). |
| `service` | Keep the dashboard running in the background (starts at login). |
| `config` | Persist the remote-only preference. |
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

Ranks stored postings by their offline score, batch-triages titles with Claude, then deep-scores the
survivors. Preview the plan and cost with `--dry-run` before spending anything.

| Option | Meaning |
| --- | --- |
| `--dry-run` | Print the plan + estimated cost and exit without spending. |
| `-l`, `--limit N` | Deep-score at most N postings (default 100). |
| `--min-heuristic N` | Only consider postings scoring at least N on the free scorer (default 30). |
| `--remote` / `--no-remote` | Override the saved remote-only filter for this run. |
| `--rescore` | Re-score postings already Claude-scored in a prior run. |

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

```bash
npm run cli -- list
npm run cli -- list --min-score 70 --remote-only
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
| `service start` / `stop` | Start or stop it now. |
| `service status` | Show whether it's running, plus recent log lines. |

```bash
npm run cli -- service install
npm run cli -- service status
```

## `config` — persist the remote-only preference

Saves the remote-only preference applied by `score` (overridable per-run with `--remote` / `--no-remote`).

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
