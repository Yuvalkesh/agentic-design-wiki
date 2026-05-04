# Workflow — Query

Answer a question against the wiki without writing anything.

## Steps

1. **Read `index.md`** to find candidate entities.
2. **Read the candidates** — full file, not just frontmatter.
3. **Cross-reference backlinks** — follow `[[links]]` two hops deep when relevant.
4. **Answer** with citations: `(see [[entity-name]])`.

## Don't

- Don't summarize from frontmatter alone.
- Don't invent entities that don't exist — if it's missing, say so.
- Don't write to `wiki/` from a query. If you find gaps, file them as a `decisions/` entry recommending the next ingest.
