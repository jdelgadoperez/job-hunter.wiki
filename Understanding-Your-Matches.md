# Understanding your matches

## What a match is

Every open role you scan gets a **score from 0 to 100** — how well it fits your resume — along with:

- the **skills you share** with the role,
- the **skills the role wants that your resume doesn't show**, and
- (once you've run the [`score`](FAQ#scoring) step) a **short rationale** from Claude explaining the fit.

A plain `scan` scores every role with the free offline scorer. The Claude rationale only appears
after you run `npm run cli -- score` — see the [FAQ](FAQ#scoring).

The list is sorted best-first. By default, `list` shows roles scoring **50 or higher**.

## How the offline score works

The free offline scorer looks at two things:

- **Skills (60% of the score).** Skills are found in your resume and in each role by matching the
  skill dictionary (editable on the Skills tab). The skill score is the share of the role's skills
  you have. It only counts skills in your areas (dictionary categories where you have at least 2
  skills), so boilerplate like "onboarding" or "tax" doesn't count against you. A role that matches
  fewer than 3 of your skills only gets partial credit, so one stray keyword can't push an unrelated
  role to the top.
- **Title (40%).** Add **role keywords** on the Skills tab: title words like "platform", "backend"
  or "staff". Each one found in a role's title earns half of the title credit. Uploading a resume
  suggests keywords from your job titles, and you choose which to add. With no role keywords, the
  score is skills only.

Claude deep-scoring replaces this with a read of the full job description, and a scan never
overwrites a Claude score.

### Remote and location

If you set **Home country** in Settings, on-site roles in other countries rank lower. If you turn on
the remote preference (`config remote on`), non-remote roles rank lower. Either way they still appear,
just further down, and they're skipped when deep-scoring so you don't pay for them. To hide them
instead, use the **Remote only** toggle or **Country** filter on the Matches tab.

"Remote" comes from the job board's own remote flag when it has one, otherwise from the location
text. A role with an unknown location counts as remote, and the Country filter keeps roles whose
country couldn't be worked out (badged "Unknown location"), so nothing is hidden by accident.

## What the score means

A higher score means more of what the role asks for already appears in your resume. It is a
*ranking* aid, not a verdict — a 60 worth applying to beats a 90 you're not interested in. Treat it
as "look at these first," not "only these."

## Why is my list empty or short?

A few common reasons, and the fix for each:

- **The score cutoff is hiding them.** `list` defaults to 50+. See everything:
  ```bash
  npm run cli -- list --min-score 0
  ```
- **You haven't deep-scored with Claude.** A plain `scan` uses the free keyword scorer, which tends
  to score lower and shallower. Run the [`score`](FAQ#scoring) step (needs an Anthropic API key) for
  semantic scoring with rationales.
- **You have no role keywords.** Without them the title part of the score is unused. Add a few on
  the [Skills tab](Using-the-Dashboard#skills).
- **Your skill profile is thin.** If the resume parser missed skills, fewer roles match. Add the
  missing ones in the dashboard's [Skills tab](Using-the-Dashboard#skills).
- **It was a quiet scan.** Companies that failed to load are skipped (with warnings). Re-running the
  search later often picks them up.

## Skills come from your resume

Scoring compares each role to the **skills** extracted from your resume. If those are wrong or
incomplete, your matches will be too — so it's worth reviewing them in the
[Skills tab](Using-the-Dashboard#skills) after your first search.
