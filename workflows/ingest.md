# Workflow — Ingest

Run when a new source / asset / decision needs to enter the wiki.

## Steps

1. **Place** the raw file in `sources/` (transcript, screenshot, doc, link).
2. **Classify** — what entity types does it produce? (asset, decision, lesson, pattern, influencer, etc.)
3. **Create** entity files in `wiki/<type>/<slug>.md` using the templates in `templates/`.
4. **Backlink** every claim to the source file or another wiki page using `[[link]]`.
5. **Update `index.md`** — append the new entries to the right section.
6. **Append `log.md`** — one line per ingest with date + slug.
7. **Commit** — `git commit -m "ingest: <slug>"`.

## Quality gate

- Every new file has frontmatter.
- Every claim has a backlink.
- No duplicate entities.
