# Workflow — Lint

Weekly health check. Run on Sundays.

## Checks

1. **Orphans** — files with no inbound backlinks. Either link them or delete.
2. **Broken refs** — `[[links]]` pointing to nonexistent files.
3. **Stale** — entities with `last_updated` > 90 days that are still `status: active`. Confirm or retire.
4. **Contradictions** — two patterns that disagree without a `decision` reconciling them.
5. **Frontmatter drift** — files missing required fields per `CLAUDE.md`.
6. **Duplicate slugs** — case-insensitive uniqueness.

## Output

Write `wiki/lint-reports/YYYY-MM-DD.md` with a row per finding + recommended fix.

Commit: `git commit -m "lint: YYYY-MM-DD"`.
