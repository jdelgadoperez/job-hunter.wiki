# Using the dashboard

Start the dashboard with `npm run cli -- serve` and open the address it prints (usually
<http://localhost:4317>). It has five tabs — **Overview, Matches, Skills, Companies, Settings** — and
a light/dark theme toggle in the header. When a newer version is available, a banner appears telling
you to run `./update.sh`.

## Overview

<!-- SCREENSHOT: the Overview tab -->

Your at-a-glance home. From here you can:

- **Upload your resume** — drop in a `.pdf`/`.docx`/`.md`/`.txt` file to (re)build your skill profile.
- **Run a scan** — the **Scan now** button kicks off a search. It runs as a **background job** with
  live status (a progress bar, an elapsed-seconds counter, and a rolling log of the companies being
  visited), so you can switch tabs or close the page and it keeps going. When it finishes you'll see
  the result plus any warning count.
- **See what changed** — the latest search's directory delta: companies that are **new** to the
  directory and ones that are **no longer listed**.

The server also **auto-refreshes** on a schedule (every 6 hours by default; tune with
`serve --refresh-hours N`, or `--refresh-hours 0` to disable).

## Matches

<!-- SCREENSHOT: the Matches tab -->

Your ranked roles, best-first, each with its score, matched and missing skills, and — once you've
run the CLI [`score`](FAQ#scoring) step — a Claude rationale.

- **Minimum-score slider** filters the list (defaults to 50).
- **Save** or **dismiss** any match. Dismissed matches hide by default.
- Toggles let you **Show expired** (roles that have since closed, dimmed with an "expired" badge —
  handy for finding one you already applied to) and **Show dismissed**.

Why roles expire is explained in the
[re-scan reference](https://github.com/jdelgadoperez/job-hunter/blob/main/docs/re-scan-behavior.md).

## Skills

<!-- SCREENSHOT: the Skills tab -->

Two panels:

- **Your skills** — the skills pulled from your resume, which every score is based on. Add ones the
  parser missed and remove any that are wrong; better skills mean better matches. Worth a look after
  your first search.
- **Skill dictionary** — the full vocabulary the resume parser recognizes (a broad ~340-term default
  ships out of the box). Search it, add new terms, or remove ones you don't want recognized.

## Companies

<!-- SCREENSHOT: the Companies tab -->

The companies you track yourself, scanned alongside the public directory and the free remote-job
feeds. Add one by its careers-page URL, or remove one you're no longer interested in. A separate
**Review manually** list surfaces directory companies on hosts the tool won't auto-scan
(LinkedIn/Indeed), with links so you can check them by hand.

## Settings

<!-- SCREENSHOT: the Settings tab -->

Your scoring setup — your **Anthropic API key** and **scorer model**. Optionally a
[The Muse](https://www.themuse.com) API key (an extra lead source) and a remote **feed URL + key**
(the optional hosted shared feed). All secret keys are **write-only**: they're stored but never sent
back to the browser, so you'll see a "key is set" placeholder rather than the value. See the
[FAQ](FAQ#scoring) for what the scoring settings change.
