# Workflow — Edit

Run when an existing entity needs to be renamed, merged, split, or deprecated.

## Steps

1. **Locate** the entity file.
2. **Plan** the change in 1-2 lines at the top of this scratch session.
3. **Apply** the change.
4. **Propagate backlinks** — grep for `[[old-name]]` and update.
5. **Recompute computed fields** — anything in frontmatter that references other entities.
6. **Update `index.md`** if the listing changed.
7. **Append `log.md`** with the action.
8. **Commit** — `git commit -m "edit: <slug>"`.

## Special cases

- **Merge** — keep the older slug as a redirect (one-line file pointing to the new entity).
- **Deprecate** — set `status: retired`, do not delete. Add a "superseded by" line.
