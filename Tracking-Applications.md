# Tracking applications

Once you apply somewhere, job-hunter can track it for you: where each application stands, a dated
history of what happened, and the prep documents that go with it. It all lives in the same local
database as your matches, and it's never sent anywhere (not even to the optional hosted feed).

## Adding an application

The easiest way is to **Mark applied** on a role in the dashboard's **Matches** tab. That opens an
application for it automatically, with the company, role and link filled in.

For a role you found somewhere else, use **Add an application** on the **Applications** tab, or the
terminal:

```bash
npm run cli -- app add Acme "Staff Engineer" --url https://acme.example/jobs/1
```

Applications copy the company, role and URL rather than depending on the posting, so they outlive
postings that close and work for roles job-hunter never found.

If you un-mark a match, its application is deleted only if you haven't touched it yet (no extra
notes, no documents). Otherwise it's kept and just unlinked from the match.

## Statuses and notes

Each application has a status:

| Status | Meaning |
| --- | --- |
| `applied` | You've sent it. |
| `screened` | You've had a recruiter or screening call. |
| `interviewed` | You're in, or through, the interview loop. |
| `offered` | You have an offer. |
| `rejected` / `ghosted` / `withdrawn` | It's closed. |

Change the status from the dropdown on the **Applications** tab (or with `app status`). Every change
is logged as a dated note, and you can add your own notes too (`app note`). Expand a row to see its
full note history.

```bash
npm run cli -- app status acme interviewed
npm run cli -- app note acme "Onsite loop Nov 18"
npm run cli -- app list                # active applications
npm run cli -- app list interviewed    # just one status
```

Wherever a command takes a company, you can type part of the name (case doesn't matter) or the
application's id. If the name matches more than one application, it lists the ids to use.

## Archiving

Closed applications (rejected, ghosted, withdrawn) can be archived to keep the active list short.
Archive one from its row on the Applications tab, or with `app archive <company>`. Run
`app archive` with no company to see which ones are eligible. `app unarchive` brings one back.

## Documents

Each application can carry documents: interview prep, the job description, the resume you sent,
diagrams.

- **Markdown and text files** are stored as **notes**. Open one on the Applications tab to read it
  rendered (tables included), edit it, or start a new one.
- **Everything else** (PDFs, images, slides) is copied into the `docs/` folder next to your
  database. Open it from the dashboard and it opens in a new tab.

From the terminal, `app docs <company>` lists an application's documents and `app doc <company>
<name>` prints a note, so you can pipe it into another tool. Deleting an application deletes its
documents too.

### Importing prep folders

If you keep a folder per company (for example a `job-hunt` repo with `acme/prep.md`), import them
all at once:

```bash
npm run cli -- app import-docs ~/code/job-hunt
```

Each company folder, including those under `archive/`, is attached to the application with the same
company name. Folders that don't match an application are listed with the command to import them
into a specific one (`--into <company>`). Hidden files like `.DS_Store` are skipped. Re-running skips
documents that are already attached; add `--overwrite` to replace them.

## Coming from `jt`?

job-hunter replaces the old standalone `jt` tracker. Copy your history over once:

```bash
npm run cli -- app import
```

It reads `~/.jobtrack/jobtrack.db` (or `$JOBTRACK_DB`, or a path you pass), never modifies that
database, and is safe to re-run. `app export --file apps.md` writes your applications back out as
markdown in the same format `jt export` used.

See the [[CLI Reference|CLI-Reference#app--track-your-applications]] for every `app` subcommand.
