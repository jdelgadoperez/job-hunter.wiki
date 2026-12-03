# Using the dashboard

The dashboard is the main way to use job-hunter — you can do everything here without touching the
terminal: upload your resume, run scans, deep-score with Claude, and browse your ranked matches.

Start it with `npm run cli -- serve` and open the address it prints (usually
<http://localhost:48373>). It has six tabs — **Home, Matches, Applications, Skills, Companies, Settings** — and
a light/dark theme toggle in the header. When a newer version is available, a banner appears telling
you to run `./update.sh`.

## Home

<!-- SCREENSHOT: the Home tab -->

Your at-a-glance home. From here you can:

- **Upload your resume** — in **Your profile**, drop in a `.pdf`/`.docx`/`.md`/`.txt` file to
  (re)build your skill profile. It also suggests role keywords from your job titles, which you can
  add on the Skills tab.
- **Run a scan** — in **Scan for jobs**, the **Scan now** button kicks off a search. By default it's **incremental** — it
  skips companies checked recently (within the freshness window) and re-visits only the rest, so
  routine scans stay quick; companies you track yourself are always checked. Tick **Rescan all** beside
  the button to re-visit every company now. It runs as a **background job** with live status (a
  progress bar, an elapsed-seconds counter, and a rolling log of the companies being visited), so you
  can switch tabs or close the page and it keeps going. When it finishes you'll see the result plus any
  warning count.
- **Deep-score with Claude** — the **Deep-score with Claude** panel scores the best matches with
  Claude for sharper relevance (it reads the full job description against your resume). Click
  **Preview** first to see the estimated cost, then **Deep-score** to run it — with the same live
  progress bar and rolling log as a scan. A **Limit** sets how many postings to score this run
  (highest matches first; already-scored ones are skipped, so re-run to work down a large backlog),
  and toggles let you score **Remote only** or **Re-score already-scored** postings. Needs an
  Anthropic API key (add one in Settings); without it this panel is disabled.
- **See what changed** — **Last scan** shows the latest search's directory delta: companies that are **new** to the
  directory and ones that are **no longer listed**.

The server also **auto-refreshes** on a schedule (every 6 hours by default; tune with
`serve --refresh-hours N`, or `--refresh-hours 0` to disable).

## Matches

<!-- SCREENSHOT: the Matches tab -->

Your ranked roles, best-first, each with its score, matched and missing skills, and — once you've
[deep-scored](FAQ#scoring) them (from the Home tab's deep-score panel or the CLI) — a Claude rationale. A count
at the top shows how many matches the current filters surface. Each role also has quick research
links (company website, Glassdoor, LinkedIn, Crunchbase) and a **Remote** badge where detected.

- **Search box** — filter by title, company, or location (press Enter or click away to apply).
- **Minimum-score slider** filters the list (defaults to 50).
- **Remote only** and a **Country** dropdown narrow the list further; the country filter also keeps
  roles whose location couldn't be determined (badged "Unknown location" on each role), and the count
  at the top notes how many of the shown matches fall into that bucket.
- **Save**, **Mark applied**, or **dismiss** any match. Dismissed matches hide by default. Saved
  and applied are mutually exclusive (one action per role, not both at once), so marking a
  **saved** role **applied** asks you to confirm first rather than silently dropping the save.
- Toggles let you **Show expired** (roles that have since closed, dimmed with an "expired" badge —
  handy for finding one you already applied to) and **Show dismissed**.
- An **Applied (N)** view collects everything you've marked applied, including roles that have since
  expired.
- A **Clear filters** button appears once any filter is active, resetting search, score, remote,
  country, and the show-toggles back to their defaults in one click.
- Results load 50 at a time with a **Show more** button beneath the list, so a broad filter
  combination on a large database stays responsive instead of rendering everything at once.

Why roles expire is explained in the
[re-scan reference](https://github.com/jdelgadoperez/job-hunter/blob/main/docs/re-scan-behavior.md).

## Applications

<!-- SCREENSHOT: the Applications tab -->

The roles you've applied to. Marking a match applied puts it here automatically, and **Add an
application** covers roles you found elsewhere.

- Change an application's **status** from its dropdown, or **filter by status** at the top.
- **Search** across company, role, and notes.
- **Expand a row** to see its dated note history, add a note, and see its **documents**: open a
  markdown note to read it rendered, edit it, or create a new one; other files (PDFs, images) open
  in a new tab.
- **Archive** closed applications (rejected, ghosted, withdrawn) to keep the list short.

See [[Tracking Applications|Tracking-Applications]] for statuses, documents, and importing from the
old `jt` tracker.

## Skills

<!-- SCREENSHOT: the Skills tab -->

Three panels:

- **Your skills** — the skills pulled from your resume, which every score is based on. Add ones the
  parser missed and remove any that are wrong; better skills mean better matches. Worth a look after
  your first search.
- **Role keywords** — title words that describe the roles you want (for example "platform",
  "backend", "staff"). A role whose title contains one scores higher. After a resume upload, words
  from your job titles are offered as suggestions; click one to add it. See
  [[Understanding Your Matches|Understanding-Your-Matches#how-the-offline-score-works]].
- **Skill dictionary** — the full vocabulary the resume parser recognizes (a broad ~340-term default
  ships out of the box). Search it, add new terms, or remove ones you don't want recognized.

## Companies

<!-- SCREENSHOT: the Companies tab -->

The companies you track yourself, scanned alongside the public directory and the free remote-job
feeds. Add one by its careers-page URL in **Track a company**, or remove one you're no longer
interested in (removal asks you to confirm). A separate **Review manually** list surfaces directory companies on hosts the tool
won't auto-scan (LinkedIn/Indeed), with links so you can check them by hand.

A **Needs attention** panel appears when some companies have failed to load on several consecutive
scans — it shows the error and failure count, with a **Rescan** button that retries just those
companies in the background.

**All companies** lists every company a scan covers (the directory plus your tracked list): how each
one is scanned (Greenhouse, Lever, Ashby, Workday, a rendered web page, or not scanned), its open
roles, when it was last checked, and whether it's failing. Search it, or filter to tracked, failing,
or not-scanned companies.

## Settings

<!-- SCREENSHOT: the Settings tab -->

Your scoring setup — your **Anthropic API key**, the **scorer model** (pick Claude Sonnet 5.5, Haiku
5.5 or Opus 5.5 from the list, or choose "Other model…" and type any model ID), and your **home
country**. **Scan freshness (hours)** sets how long a company stays
"fresh" before a normal scan re-visits it (default 24); set it to `0` to always rescan every company,
or tick **Rescan all** on the Home scan panel to override it for a single run. Optionally a
[The Muse](https://www.themuse.com/developers/api/v2) API key (an extra lead source) and a remote **feed URL + key**
(the optional hosted shared feed). All secret keys are **write-only**: they're stored but never sent
back to the browser, so you'll see a "key is set" placeholder rather than the value. See the
[FAQ](FAQ#scoring) for what the scoring settings change.

## Keep the dashboard always running

By default `serve` runs in your terminal and stops when you close it. To have the dashboard start
automatically at every login and keep running in the background — no terminal needed — install it as
a per-user background service (no admin rights required). The same command works on macOS and
Windows:

```bash
job-hunter service install
```

The dashboard stays available at <http://localhost:48373> after every login. Manage it with:

| Command | What it does |
| --- | --- |
| `job-hunter service install` | Start at login, from now on (and start it now) |
| `job-hunter service start` / `stop` / `restart` | Start, stop, or restart it now |
| `job-hunter service status` | Is it running? (also shows recent log lines) |
| `job-hunter service uninstall` | Stop starting it at login |

Under the hood this uses a launchd LaunchAgent on macOS and a Task Scheduler task on Windows, and
logs to `dashboard.log` in your data folder (`~/.job-hunter/logs/` on macOS/Linux,
`%APPDATA%\job-hunter\logs\` on Windows). Running `./update.sh` (or `./update.ps1`) restarts the
service automatically, so updates go live with no extra steps.
