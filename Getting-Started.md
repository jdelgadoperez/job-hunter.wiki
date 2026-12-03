# Getting started

This walks you from a fresh install to your first ranked list of jobs. It takes about ten minutes,
most of which is the first search running.

## 1. Install the prerequisites

<!-- SCREENSHOT: terminal after a successful install -->

You need [Node.js](https://nodejs.org) (version 22 or newer; version 24 is recommended). That is
the only thing to install manually — everything else is handled for you.

Once you have Node.js, run the one-step installer from the repo folder:

**macOS or Linux:**
```bash
./install.sh
```

**Windows 11+ (PowerShell):**
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer runs `npm install`, downloads the browser the tool uses to read company career pages
(Chromium), builds the web dashboard, and seeds the skill dictionary. It also offers to add a
`job-hunter` command to your PATH, so you can type `job-hunter <command>` instead of
`npm run cli -- <command>`. It is safe to run more than once.

## 2. Add your resume

The installer will ask for your resume during setup. If you skipped that step, or want to update
your resume later, run:

```bash
npm run cli -- profile ./resume.pdf
```

Your resume can be a `.pdf`, `.docx`, `.md`, or `.txt` file. This extracts your skills and stores
them locally — your file never leaves your machine. You can also upload it from the dashboard's
**Home** tab.

Then add a few **role keywords** on the dashboard's **Skills** tab: title words like "platform",
"backend" or "staff". They make up 40% of the free score, and after a resume upload the tab suggests
some from your job titles.

Setup also asks whether to add an Anthropic API key. With a key, your matches are scored by Claude
for a much better fit; without one, a free offline scorer is used. You can add a key later — see the
[FAQ](FAQ#scoring).

## 3. Open the dashboard

The dashboard is the main way to use job-hunter — you'll run your search, deep-score, and browse
results all from there. Start it with:

```bash
npm run cli -- serve
```

<!-- SCREENSHOT: the dashboard Home tab -->

Open the address it prints (usually <http://localhost:48373>). Prefer the terminal? Every step below
has a CLI equivalent, noted as you go.

## 4. Run your first search

On the **Home** tab, click **Scan now**. It reads the company directory, fetches each company's
open roles, and ranks them against your resume with the **free offline scorer** — costing nothing and
needing no API key. You'll see a live progress bar as it works; a company that fails to load is
skipped with a warning, and the search still finishes.

Later scans are **incremental** — they skip companies checked within the last day (the freshness
window) so re-running stays fast. To re-visit everything, tick **Rescan all** beside **Scan now**.

*(CLI equivalent: `npm run cli -- scan`; `scan --all` forces a full re-visit, `scan --freshness-hours N`
changes the window.)*

## 5. (Optional) Deep-score the best matches with Claude

If you added an Anthropic API key, the **Deep-score with Claude** panel on the Home tab has
Claude score the strongest matches and write a short rationale for each — the only step that spends
API budget. Click **Preview** to see the estimated cost first, then **Deep-score**. Skip it and you
stay on the free scorer.

*(CLI equivalent: `npm run cli -- score --dry-run` to preview, then `npm run cli -- score --limit 50`.)*
See the [FAQ](FAQ#scoring) for how scoring works and what it costs.

## 6. See your matches

Open the **Matches** tab — your ranked roles, best-first. By default it shows only matches scoring
**50 or higher**, so if your first search looks short, that's the filter, not a lack of roles: drag
the **Minimum-score** slider down to see more. Filter, save, or dismiss them as you go.

*(CLI equivalent: `npm run cli -- list`; add `--min-score 0` to show every match.)*

## 7. (Optional) Track your own companies

Want a company that isn't in the public directory? Add it and it'll be scanned alongside everything
else — and unlike directory companies, tracked ones are **always** checked on every scan. The easiest
way is the dashboard's **Companies** tab (add by careers-page URL), but you can also do it from the
terminal:

```bash
npm run cli -- track add https://boards.greenhouse.io/acme --name "Acme"
npm run cli -- track list
npm run cli -- track remove https://boards.greenhouse.io/acme
```

See the [FAQ](FAQ#tracking-your-own-companies) for which careers pages are supported.

## What's next

- Your list empty or shorter than expected? → [[Understanding Your Matches|Understanding-Your-Matches]]
- Want a tour of the dashboard? → [[Using the Dashboard|Using-the-Dashboard]]
- Applied somewhere? → [[Tracking Applications|Tracking-Applications]]
- Want the dashboard always available without a terminal open? → [keep it running at login](Using-the-Dashboard#keep-the-dashboard-always-running)
