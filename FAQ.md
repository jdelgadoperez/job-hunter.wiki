# FAQ & troubleshooting

## Scoring

**A search has two steps: a free scan and an optional deep-score with Claude.**
Scanning discovers open roles and ranks them with a **free offline scorer** — it never calls Claude
and costs nothing. Deep-scoring is a separate, opt-in step that spends your Anthropic budget to
score the best of those matches with Claude (and add a rationale). You can run both from the
dashboard (the **Home** tab) or the CLI (`scan` and `score`). If you never deep-score, you stay
entirely on the free scorer.

**What's the difference between Claude scoring and the free scorer?**
The free offline scorer is keyword-based — fast, private, but shallow. Claude reads each role's full
description against your profile and scores the fit semantically, with a short rationale. If a Claude
call ever fails, it falls back to the free scorer automatically and notes it; scoring never crashes a
search.

**How do I run Claude scoring?**
The easiest way is the dashboard: after a scan, open the **Home** tab and use the **Deep-score
with Claude** panel — click **Preview** to see the estimated cost, then **Deep-score**.
You'll get a live progress bar, and can set a **Limit** or toggle **Remote only** / **Re-score
already-scored**.

You can also do it from the terminal:

```bash
npm run cli -- score --dry-run     # preview the plan + estimated cost, no spend
npm run cli -- score --limit 50    # deep-score up to 50 postings not yet scored
```

Either way, scoring ranks postings by their free offline score and skips ones it already scored
(unless you re-score). Claude first triages the titles in cheap batches and drops ones that clearly
don't fit you; those are remembered, so later runs don't pay to triage them again. It then
deep-scores the survivors, up to your limit. Raising the limit adds more postings to the run, and
re-running works down a large backlog. It stops cleanly if it hits your provider's usage limit.

**How do I add or change my API key / model?**
The easiest way is the dashboard's **Settings** tab (see [[Settings]] for what each option does). You
can also re-run `npm run setup`, or set these directly in your local settings:

| Setting | Meaning | Default |
|---|---|---|
| `anthropicApiKey` | Anthropic API key for Claude scoring | unset → free offline scorer |
| `scorerModel` | Model used for deep-scoring | `claude-sonnet-5-5` |
| `scorerProvider` | Scoring provider | `anthropic` |
| `scanFreshnessHours` | Hours a company stays fresh before a normal scan re-visits it (`0` = always rescan) | `24` |

The `ANTHROPIC_API_KEY` environment variable is honored as a fallback if the setting isn't stored.

**Does re-running a search cost me again?**
Scanning is always free. Deep-scoring costs only when you run it: it spends Anthropic budget on the
postings it scores, and skips ones it already scored unless you choose to re-score — so a routine
re-score after a fresh scan only pays for genuinely new roles. Use **Preview** in the dashboard (or
`score --dry-run` on the CLI) to see the cost before spending. (More detail in the
[re-scan reference](https://github.com/jdelgadoperez/job-hunter/blob/main/docs/re-scan-behavior.md).)

**Does every scan re-check every company?**
No. By default a scan is *incremental* — it skips directory companies checked within the freshness
window (24 hours by default) and re-visits only the rest, so routine scans stay fast. Companies you
track yourself are always checked. To force a full re-visit, tick **Rescan all** on the Home scan
panel, run `scan --all`, or set **Scan freshness (hours)** to `0` in Settings. (Skipping a fresh
company never expires its roles — only a full scan reconciles the directory and ages out closed
roles.)

## Your results

**A role I applied to disappeared — where is it?**
It closed and was marked expired. In the dashboard's **Matches** tab, turn on **Show expired** to
find it.

**What does "no longer listed" mean on the Home tab?**
The company left the public directory (or you stopped tracking it). Roles already found stay until
they close on their own.

## Tracking your own companies

Want a company that isn't in the public directory? Add it and it'll be searched alongside everything
else. The easiest way is the dashboard's **Companies** tab, but you can also do it from the terminal:

```bash
npm run cli -- track add https://boards.greenhouse.io/acme --name "Acme"
npm run cli -- track list
npm run cli -- track remove https://boards.greenhouse.io/acme
```

Use the company's careers-page URL. Roles on a known applicant-tracking system (Greenhouse, Lever,
Ashby, Workday, Rippling, Recruitee, SmartRecruiters, BambooHR, UKG, Breezy, and Workable) are read
quickly through their public feeds; any other careers page is opened in a browser and read for its
job listings.

## Privacy

Everything runs on your machine. Your resume and matches live in a single file on your computer. The
only things that leave your machine are the public job pages the tool reads and — *only if you turn
on Claude scoring* — the role text and your profile sent to Anthropic's API. The tool deliberately
does **not** read sites like LinkedIn or Indeed.

**Where is my data stored?**

- macOS / Linux: `~/.job-hunter/jobhunter.db`
- Windows: `%APPDATA%\job-hunter\jobhunter.db`

Application documents that aren't notes (PDFs, images) are kept in a `docs/` folder next to it, and
each scan writes a run log to `logs/` there (the 5 most recent are kept). Back up the database and
`docs/` together.

Set `JOB_HUNTER_HOME` to move it all. Delete the database file to start completely fresh.

## Common problems

- **"No profile yet"** — you haven't added a resume. Run `npm run cli -- profile <resume>` or re-run `npm run setup`.
- **A company page won't load / Chromium error** — install the browser the tool uses:
  `npx playwright install chromium chromium-headless-shell`. A single company failing is just a
  warning and doesn't stop the search.
- **Scores look shallow and there's no rationale** — you're on the free offline scorer; add an
  Anthropic API key (re-run setup) for Claude scoring with rationales.
- **The CLI crashed with an error** — it prints a `Report this:` link. Please file it at
  [github.com/jdelgadoperez/job-hunter/issues/new](https://github.com/jdelgadoperez/job-hunter/issues/new)
  using the bug-report template (it asks for the command you ran, your OS, and your Node version).
- **Start over completely** — delete the database file above and re-run setup.

---

*For developers: [CONTRIBUTING.md](https://github.com/jdelgadoperez/job-hunter/blob/main/CONTRIBUTING.md) covers the dev setup, and the [docs folder](https://github.com/jdelgadoperez/job-hunter/blob/main/docs/README.md) covers internals.*
