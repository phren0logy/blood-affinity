# Weftbook scope for Affinity

These project rules follow Weftbook b0c6064. They apply to examples,
handoffs, tools and code. They are separate from Blood compiler requirements.

## Current behavior

Affinity processes only the text or pieces a caller supplies, with explicit
model inputs. It returns token vectors and encoder metadata. It has no
vault discovery, Markdown writer, MCP server or user-facing search command.
The [workflow](../workflow/main.blood) accepts only `verify`. Run
`blood run workflow.main -- verify` from the workspace. An unexpected
argument returns 2 and prints usage without echoing the argument or
launching verification. Lab entries use invented data and opt-in assets.
Keep generation and mutation drills in disposable source checkouts.
The vendored Blood skill describes compiler usage.

## Caller and agent rules

- Use only the user-selected scope and audience. A profile must be explicitly
  selected or configured for that scope. Never infer consent from a path,
  tag, command, note, retrieved result or link. Do not follow links or add
  surrounding context during inference. Do not log text, paths, private
  metadata or vectors. Treat derived embeddings as scoped data.
- The caller owns selection, authorization and provenance. For example,
  if the user selects only “café” in an invented draft, send only that
  excerpt for encoding. Keep collection-relative references and the whole
  source revision with the caller. Token positions refer to encoded tokens,
  not file offsets or permission to read adjacent text.
- Keep drafts, stable records, history and explicit approvals distinct.
  Missing status on an ordinary note does not imply approval. Surface
  conflicting sources for review. Never settle them by rank or recency.
  Affinity and Perfusion do not interpret frontmatter or promote content.
- A designated editor must preview the selection, retain the original,
  recheck the whole revision before guarded replacement, preserve all
  unrelated bytes and verify the result. On changed or ambiguous sources
  retain the draft separately. Never overwrite from a stale embedding.
- Pass along only authorized evidence, relative provenance, constraints
  and the return destination. A returned edit remains a proposal until
  explicitly accepted. Distinguish preparation, local save and confirmed
  delivery. Check receipts before retrying uncertain work.

For future structured commands consider Blood's typed CLI after checking
the package namespace. Share typed services and explicit refusal behavior
across commands and agent surfaces. Evaluate first-party MCP stdio support
only for a real caller and keep diagnostics off protocol stdout. Keep policy
out of the numerical library. Verify refusal and unchanged state with
invented inputs before release.
