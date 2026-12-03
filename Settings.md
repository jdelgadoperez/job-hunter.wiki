# Settings

Everything you can configure lives on the dashboard's **Settings** tab. This page explains what each
setting does and when you'd change it. All of these are optional — job-hunter works out of the box
with none of them set (using the free offline scorer).

Secret keys are **write-only**: once saved, the dashboard shows a "key is set" placeholder rather than
the value, and the key is never sent back to the browser.

## Scoring

| Setting | What it does | Default |
| --- | --- | --- |
| **Anthropic API key** | Enables Claude scoring. Without it, job-hunter uses the free offline scorer (keyword matching) and the Home tab's deep-score panel is disabled. | unset → free offline scorer |
| **Scorer model** | The Claude model used for deep-scoring. Pick Claude Sonnet 5.5 (balanced), Haiku 5.5 (cheapest, good for big backlogs) or Opus 5.5 (most thorough, about twice Sonnet's price), or choose "Other model…" and type any model ID. | Claude Sonnet 5.5 |
| **Home country** | Your country (for example `US`). On-site roles in other countries are ranked lower and skipped when deep-scoring, so you don't spend Claude budget on roles you can't take. Filled in from your resume when possible. | unset |

The `ANTHROPIC_API_KEY` environment variable is honored as a fallback if the setting isn't stored.

## Scanning

| Setting | What it does | Default |
| --- | --- | --- |
| **Scan freshness (hours)** | How long a company stays "fresh" before a normal (incremental) scan re-visits it. Set to `0` to always re-scan every company. You can also override it for a single run with **Rescan all** on the Home scan panel. | `24` |

## Extra lead sources and the remote feed (optional)

| Setting | What it does | Default |
| --- | --- | --- |
| **The Muse API key** | Adds [The Muse](https://www.themuse.com/developers/api/v2) as an extra source of job leads (register an app on their developer site to get a key). | unset |
| **Remote feed URL + key** | Merges an optional hosted job feed (an experimental shared backend that runs the crawl once for everyone) into your scans. Your tracked companies are still crawled locally, and your resume and scores never leave your machine; only public posting data is exchanged. | unset |

## Related

- [[Getting Started|Getting-Started]] — where to add your API key and resume during setup
- [FAQ → Scoring](FAQ#scoring) — how the free scorer and Claude scoring differ, and what scoring costs
- [[Using the Dashboard|Using-the-Dashboard]] — the Settings tab in context
