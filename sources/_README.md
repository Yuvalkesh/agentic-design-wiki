# sources/

Immutable raw inputs the wiki digests. The LLM **reads** here but never writes.

Drop research transcripts, customer interviews, design critique notes, internal docs, screenshots, exports, or any external reference.

When you ingest something here into the wiki, run `workflows/ingest.md` — the agent will produce an entity (or several) under `wiki/` and cite back to the file in `sources/`.
