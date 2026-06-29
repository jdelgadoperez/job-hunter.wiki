# FAQ & troubleshooting

## Scoring

**A search has two steps: `scan` (free) and `score` (optional, uses Claude).**
`npm run cli -- scan` discovers open roles and ranks them with a **free offline scorer** — it never
calls Claude and costs nothing. `npm run cli -- score` is a separate, opt-in step that spends your
Anthropic budget to deep-score the best of those matches with Claude (and add a rationale). If you
never run `score`, you stay entirely on the free scorer.

**What's the difference between Claude scoring and the free scorer?**
The free offline scorer is keyword-based — fast, private, but shallow. Claude (run via `score`)
reads each role and your profile and scores the fit semantically, with a short rationale. If a
Claude call ever fails, `score` falls back to the free scorer automatically and notes it; scoring
never crashes a search.

**How do I run Claude scoring?**
After a `scan`, run:

```bash
npm run cli -- score --dry-run     # preview the plan + estimated cost, no spend
npm run cli -- score --limit 50    # deep-score the best postings from the last scan
```

`score` ranks postings by their free heuristic score, batch-triages titles, then deep-scores the
survivors (bounded by `--min-heuristic` and `--limit`), skips postings it already scored (unless
`--rescore`), and aborts cleanly if it hits your provider usage limit. **LLM scoring is CLI-only
today** — the dashboard shows heuristic scores until you run `score`.

**How do I add or change my API key / model?**
Re-run `npm run setup`, or set these in your local settings:

| Setting | Meaning | Default |
|---|---|---|
| `anthropicApiKey` | Anthropic API key for LLM scoring | unset → heuristic scoring |
| `scorerModel` | Model used for `score` | `claude-sonnet-4-6` |
| `scorerProvider` | LLM provider | `anthropic` |

The `ANTHROPIC_API_KEY` environment variable is honored as a fallback if the setting isn't stored.

**Does re-running a search cost me again?**
`scan` is always free. `score` costs only when you run it: it spends Anthropic budget on the
postings it deep-scores, and skips ones it already scored unless you pass `--rescore` — so a routine
re-`score` after a fresh scan only pays for genuinely new roles. Use `score --dry-run` to see the
cost before spending. (More detail in the
[re-scan reference](https://github.com/jdelgadoperez/job-hunter/blob/main/docs/re-scan-behavior.md).)

## Your results

**A role I applied to disappeared — where is it?**
It closed and was marked expired. In the dashboard's **Matches** tab, turn on **Show expired** to
find it.

**What does "no longer listed" mean on the Overview?**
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
on LLM scoring* — the role text and your profile sent to Anthropic's API. The tool deliberately
does **not** read sites like LinkedIn or Indeed.

**Where is my data stored?**

- macOS / Linux: `~/.job-hunter/jobhunter.db`
- Windows: `%APPDATA%\job-hunter\jobhunter.db`

Set `JOB_HUNTER_HOME` to move it. Delete the file to start completely fresh.

## Common problems

- **"No profile yet"** — you haven't added a resume. Run `npm run cli -- profile <resume>` or re-run `npm run setup`.
- **A company page won't load / Chromium error** — install the browser the tool uses:
  `npx playwright install chromium chromium-headless-shell`. A single company failing is just a
  warning and doesn't stop the search.
- **Scores look shallow and there's no rationale** — you're on heuristic scoring; add an Anthropic API
  key (re-run setup) for semantic scoring with rationales.
- **Start over completely** — delete the database file above and re-run setup.

---

*For developers: the [project README](https://github.com/jdelgadoperez/job-hunter/blob/main/README.md) and [re-scan behavior reference](https://github.com/jdelgadoperez/job-hunter/blob/main/docs/re-scan-behavior.md) cover internals.*
