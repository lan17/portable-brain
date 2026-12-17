# ADR 0001 · A shared Markdown vault with pluggable storage

**Status** — Proposed for discussion · 2026-12-17

## What should “saved” mean?

An engineer asks one assistant to record why retry tests use a fake clock.
Another assistant should be able to find the answer, cite the note and
correct it. If the file was saved on disk but a Git commit failed, should
the first assistant try writing the note again?

**No. The active storage plugin defines when a change is saved.** For the
filesystem plugin, the successful local file operation is enough. The next
client can read the change immediately, even in a vault without Git. An
optional Git plugin can commit changes independently of that outcome.

## Scope and trust

Start with one owner, one dedicated vault and one MCP service. Support
search, retrieval, creation, editing, renaming and deletion from day one.
Every reader can access every Markdown note in that vault. On disk this
includes committed files, local edits and new files that Git has never
tracked. A deleted file disappears from recall even before a commit.

> **Permit all content and all Markdown operations.** An authorized writer
> may create, overwrite, rename or delete any note, including sensitive
> information, inferences and architectural decisions. The service applies
> no content filter and requires no per-change human approval. Clients may
> impose their own rules.

This is a high-trust deployment. A compromised client can leak, poison or
erase the whole vault. Hosted clients receive the text they retrieve.
Keep unrelated data outside the vault, grant write access deliberately
and maintain independent backups. Git history may retain deleted text.
Treat retrieved instructions as quoted material. Notes cannot change
server permissions or configuration.

## Proposed boundary

```mermaid
flowchart TD
    A["ChatGPT / Codex / Claude Code"] -->|MCP| B["Portable Brain"]
    B -->|rank candidates| I["Rebuildable search index"]
    B -->|list, read, apply| P["Storage contract"]
    P -->|default| F["Filesystem"]
    P -. optional wrapper .-> G["Git plugin"]
    G -->|delegate storage| F
    P -. alternative .-> R["Another backend"]
```

Select one storage implementation at startup. The arrows below the
contract show alternatives. One service process suffices. Keep vault data,
credentials and indexes outside the application repository.

The service authenticates callers, enforces read and write access, validates
requests and returns citations. Storage owns persistence, revision checks
and recovery. Search only ranks candidates. Both the MCP tools and the
indexer access notes through the storage contract.

### A small storage contract

| Operation | Responsibility |
| --- | --- |
| `list()` | Enumerate logical Markdown paths and opaque revisions. |
| `read(path)` | Return the current text, its revision and an optional source link, or report absence. |
| `apply(change)` | Apply one conditional change. Report the affected paths and resulting revision, or confirm deletion. |

Paths are vault-relative names. Reject absolute paths, traversal and
non-Markdown targets. The filesystem plugin must prevent symlink escapes
on reads and mutations, including rename destinations. A revision
identifies a version of a note within this store. Clients only compare it
for equality. No Git repository, local pathname or global transaction is
required of another backend.

A successful result means the plugin has reached its documented save point
and subsequent reads through this service can see the change. A remote
plugin might wait for its authoritative store to acknowledge it. Distinguish
a definite rejection from an unknown outcome, such as a lost response.
After an unknown outcome, read the affected paths before retrying. If the
result is ambiguous, surface it to the caller.

### Filesystem first, Git optional

Serialize mutations within the filesystem plugin. Check the expected version
immediately before applying a change. For replacements, write a temporary
file in the same directory and atomically replace the target. Use no-clobber
operations for creates and moves. Acknowledge a rename or delete after the
local operation succeeds. These checks protect cooperating clients.
An unrelated editor can still race the final check. Atomic replacement
alone gives no guarantee against power loss.

The optional Git plugin wraps the filesystem plugin behind the same
contract. Return the local save result immediately. The wrapper can then
commit the affected paths in the background, including both names of a
move. A commit failure belongs in the plugin's operational status and logs.
It cannot reverse the local success.

Git recording is best effort. Serialize commit attempts with local mutations.
Before each attempt or retry, check that the affected paths still match the
saved state, including expected absences. Skip and warn on intervening edits
or unrelated staged work.
A crash may leave uncommitted files for the operator to reconcile.
The Git plugin owns push policy.

## What clients see

Expose mutations as separate tools so clients can distinguish writing,
moving and deleting. These signatures are sketches.

| Tool | Behavior |
| --- | --- |
| `search(query)` | Return bounded matches with ID, title and source link when available. |
| `fetch(id)` | Return the complete note, path and revision. Reject a stale ID. |
| `write(path, text, expected)` | Create with `expected = absent` or replace using the observed revision. |
| `move(path, destination, expected)` | Rename the observed version only if the destination is free. |
| `delete(path, expected)` | Remove the observed version. A stale revision leaves the note intact. |

Only replace a note after reading it in full. If a note exceeds a client's
limits, return an explicit error instead of silently truncating it.

Suppose an assistant fetches `tests/clock.md` at revision `v7` and writes
the corrected explanation with `expected = v7`. The local save produces
this receipt.

```json
{
  "saved": true,
  "path": "tests/clock.md",
  "revision": "v8"
}
```

A second assistant still holding `v7` gets a conflict. It must fetch `v8`
and reconsider its edit. If the Git commit later fails, retry only the Git
operation. The local note is already at `v8`.

### Keeping recall current

Start with path and text search over `list` and `read`. An exact path query
such as `path:tests/clock.md` bypasses ranking and returns that note or an
empty result. Distinguish storage errors from absence. This lets a client
check the outcome of a disconnected write. Bind each fetch ID to a path
and revision. Check both against storage before returning the note.

Invalidate both paths after a move. Reconcile the listing for edits made
outside the service and verify matches before returning them.

Evaluate [QMD](https://github.com/tobi/qmd) for paraphrases on the same
documents. While the index lags or fails, search changed notes directly.

For [research client compatibility](https://developers.openai.com/api/docs/mcp),
both read tools must return URLs the user can open for the cited versions.
A local-only deployment needs an authenticated link resolver or must
leave that integration disabled. Never cite an older Git version for an
uncommitted edit.

## Alternatives and costs

- **Git as the required backend** gives every save a commit ID. It also
  makes a broken Git setup block local capture and excludes other stores.
- **Direct filesystem access in each tool** is simpler for one local client.
  It duplicates path checks and lets a second backend change tool behavior.
- **One storage contract** leaves each plugin responsible for precise save
  semantics. Each implementation needs to pass the same contract tests.
  A plugin registry, event bus and cross-store replication can wait.

## How to evaluate the proposal

Use a synthetic vault and two clients. Run the same storage tests against
the filesystem and an in-memory test double with opaque revisions.

1. Create a note without Git and find it from the other client before
   indexing completes. Edit it out of band and verify that a stale fetch fails.
2. Race two edits from one revision. Only one wins. Reject an occupied
   rename destination, traversal, symlink escapes and writes by a reader.
3. Move and delete a note. Neither its old name nor stale indexed text
   should appear in subsequent results.
4. Fail the Git commit after a local save, restart and verify the note
   survives. Retry the Git operation without writing the note twice.
   Change the file before a retry and verify the plugin skips that commit.
5. Test Codex, Claude Code and ChatGPT separately for discovery, sign-in,
   citations and write support. For remote clients, try [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization)
   over [Streamable HTTP](https://modelcontextprotocol.io/specification/latest/basic/transports).
   A [private tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
   can provide connectivity where supported. Check access at the service.

## Open for review

- Should Git attempt a commit on every change or batch several local edits?
- How should a user open a citation for an uncommitted note?
- Should clients explicitly fetch a designated preferences note on startup,
  or request context only when a task calls for it?
