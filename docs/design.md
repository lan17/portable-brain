# Portable Brain design

**Draft for review** · 17 December 2026 · No service has been implemented yet.

Portable Brain lets several AI assistants share one Markdown vault over the
Model Context Protocol (MCP). A note saved by one assistant should be readable
by the next, even if an optional index is rebuilding or Git is offline.
The storage plugin decides when the save has succeeded.

## Motivation

An engineer tells one assistant why retry tests use a fake clock. A week later,
another assistant suggests deleting the clock to simplify the tests. Today
the engineer may have to find the earlier conversation and explain the
decision again. The useful answer is a link to the rationale, the text that
supports it and a way to correct it if the tests have changed.

The durable unit is an ordinary Markdown note. Editors and assistants share
the same text. Clients can keep their own instructions about when to look
something up and what to record. The service provides the operations those
instructions need.

## Goals and limits

The first version supports one owner, one dedicated vault and multiple clients.
It includes full Markdown reads **and writes**. The owner chooses the storage
implementation. A local deployment works without a Git remote or a search model.

| Required behavior | Consequence for the design |
| --- | --- |
| Readers see every note in the configured vault. | The filesystem includes saved edits and untracked Markdown. Git history does not determine visibility. |
| A successful change is readable through the service immediately. | The next read consults the store. Indexing and optional Git work can finish later. |
| One cooperating client cannot silently overwrite another's newer version. | Replacements, moves and deletes identify the version the caller observed. |
| A citation describes the text the client actually read. | A changed or missing note invalidates an old fetch ID. |
| A different store can implement the same tools. | Paths and revisions cross the interface. Local filenames, commit IDs and database handles stay inside plugins. |

Defer shared workspaces with different document permissions, distributed
write coordination, automatic note promotion and vault-wide link rewriting.
An assistant can still propose changes to related notes individually. The
service makes no promise that a client will recall context on every turn.

## Three user journeys

1. **Capture.** An assistant creates `tests/clock.md` and receives the saved
   revision. Another client finds it by path before any background work runs.
2. **Recall.** A question about deterministic retries finds the note. The
   client fetches its text and cites the rationale. If the note changed between
   search and fetch, the client searches again.
3. **Correction.** Two assistants read the same version. One updates the
   rationale. The other gets a conflict, reads the change and decides whether
   its own edit still makes sense. A failed Git commit never asks either
   assistant to write the text again.

## Architecture

Run one service process. The operator selects one storage implementation
when starting it. The three routes below the storage contract are alternatives.

![Portable Brain ranks search results separately from the store. The filesystem can run alone or with an optional Git wrapper.](https://github.com/user-attachments/assets/f28c0283-8266-46b7-8d51-464e0c1c5712)

<details>
<summary>View the editable architecture diagram</summary>

```mermaid
flowchart TD
    C["MCP clients"] -->|Tool calls| S["Portable Brain"]
    S -->|Rank matches| I["Search index"]
    S -->|List · Read · Apply| P["Storage contract"]
    P --> F["Filesystem"]
    P --> G["Git wrapper"]
    G -->|Delegates to| F
    P --> R["Other store"]
```

</details>

| Component | Owns | Depends on |
| --- | --- | --- |
| MCP service | Authentication, tool permissions, request validation, response shapes | Search and the storage contract |
| Search | Candidate ranking and a disposable index when useful | The store's listing and note reads |
| Storage plugin | Authoritative text, version checks, save point and recovery | Its own backend |
| Optional Git wrapper | Best-effort history for filesystem changes | The filesystem plugin and Git |

One process can serialize cooperating writes and share search work. Keeping
these boundaries inside it avoids coordinating separate services. A client
cannot select a different store, repository or vault root in a tool call.

## What identifies a note?

A **vault** is the set of Markdown notes visible through one configured
store. A **memory** is information in a note. It needs no second record,
mandatory frontmatter or separate graph database.

- A **path** is a logical name such as `tests/clock.md`. It changes on rename.
  Use the store's canonical spelling. Reject invalid or ambiguous names.
- A **revision** is an opaque value for the version at a path. Compare it for
  equality only. Different text at the same path must have different revisions,
  including after an external edit or restart. Examples use `v7` and `v8` for readability.
- A **fetch ID** binds a result to its vault, path and revision. It conveys no
  authority. The service checks the requesting client on every call.

A read returns the full Markdown, including any frontmatter, aliases and
links. A replacement supplies the complete new text. An editing client must
preserve the parts it intends to keep. Moving a file changes its location
without attempting to interpret or repair references elsewhere.

## Storage plugins

A storage plugin can be a module chosen at startup. Start with three
operations and use the same contract for every backend.

```text
list()        → entries of (path, revision)
read(path)    → (path, revision, text, optional source link) or missing
apply(change) → saved receipt, conflict, rejection or unknown outcome

change = write(path, text, expected revision or absent)
       | move(path, destination, expected revision)
       | delete(path, expected revision)
```

A receipt identifies the affected paths and the resulting revision for a
surviving note. A delete confirms removal. The plugin checks preconditions
as part of applying the change. Checking only in the MCP handler would leave
a gap between reading the version and writing the file.

### What counts as saved?

Each plugin documents its acknowledgement point. Once it returns success,
a later read through this service sees the change or a subsequent change.
A remote store could wait for an authoritative acknowledgement. A plugin
that only queued a write and still returns old text cannot report success yet.

**Filesystem.** Return success when the local file operation succeeds. Serialize
service mutations, check the current version, and replace an existing file
using a temporary file in the same directory and an atomic replacement.
Create and move operations must fail if the destination exists. A rename
or deletion is visible as soon as the local operation succeeds.

This protects cooperating clients. An independent editor can race the last
check. Atomic replacement alone provides no guarantee against power loss.
The first implementation should document the supported filesystems and
their behavior under crashes.

### Optional Git history

Configure either `Filesystem(root)` or `Git(Filesystem(root))`. Both expose
the same three operations. In the second configuration, the wrapper returns
the filesystem result immediately and can attempt a commit in the background.
The sequence shows one possible ordering. A read could also arrive before
the commit attempt.

![The filesystem saves v8, the optional Git commit fails, and the next read still returns v8.](https://github.com/user-attachments/assets/3cb2b5c0-e6e4-4499-82d4-47c02eb0fa69)

<details>
<summary>View the editable sequence diagram</summary>

```mermaid
sequenceDiagram
    participant S as Portable Brain
    participant W as Git wrapper
    participant F as Filesystem
    participant G as Git
    S->>W: Replace if v7
    W->>F: Replace if v7
    F-->>W: Saved v8
    W-->>S: Saved v8
    W->>G: Commit v8
    G-->>W: Commit failed
    S->>W: Read note
    W->>F: Read note
    F-->>W: Text at v8
    W-->>S: Text at v8
```

</details>

The wrapper owns Git configuration, any push policy and failures. Limit a
commit to the affected paths, including both ends of a rename. Serialize
commit preparation with local mutations. Before committing or retrying,
verify the proposed Git tree matches the saved versions and expected
absences. Skip and report unexpected edits or unrelated staged changes.

A crash may leave a saved note without a commit. Reconcile the working tree
before retrying Git. Never replay the original edit to repair history. A
backend that requires a remote commit for success would declare its own
save point in a separate implementation.

## Search and retrieval

Start with exact paths and text search. A query such as
`path:tests/clock.md` calls `read` directly and bypasses ranking. Return an
empty result only for confirmed absence. This path also lets a client check
a write after losing the connection.

For a small vault, scanning current notes provides a simple baseline. Add
an index only if latency or paraphrase recall warrants it. For example,
evaluate [QMD](https://github.com/tobi/qmd) on “why don't the tests use wall
time?” against the same notes used for exact search.

An index can be wrong in two directions. It can return a deleted note, or
miss a newly saved one. Checking only the returned hits solves just the first
problem. With an index, use this read path.

1. Compare current paths and revisions from `list` with indexed entries.
   Drop removed paths and exclude outdated versions. Invalidate both names
   on a move. This also catches changes made by an external editor.
2. Rank current indexed entries and search new or changed notes directly.
   If the index is unavailable, fall back to scanning the store. Report an
   incomplete listing as an error so a partial result cannot imply absence.
3. Merge by canonical path and revision. Recheck candidates before returning
   them and check again on fetch. If a ranker normalizes two names to the same
   key, fall back to the exact paths.

Broad queries require a listing. Measure its cost before adding
a filesystem watcher. A search can span concurrent edits. It provides
versioned results for individual notes, without a vault-wide snapshot.

## MCP tools and clients

These are proposed logical signatures. Clients can use read-only access for
research or request write capability for editing.

| Tool | Response or effect |
| --- | --- |
| `search(query)` | Bounded results with IDs, titles and source links where supported. |
| `fetch(id)` | Complete note, path, revision and available citation. Reject changed or missing results. |
| `write(path, text, expected)` | Create with `absent` or replace the version read earlier. |
| `move(path, destination, expected)` | Move the observed version to a free name. |
| `delete(path, expected)` | Remove only the observed version. |

An editor reads the whole note before replacing it. If a note exceeds
the supported limits, fail explicitly. A partial fetch could cause an
assistant to erase the remainder on replacement.

For example, the assistant has read revision `v7` and submits this `write`
request.

```json
{
  "path": "tests/clock.md",
  "text": "# Retry tests\n\nUse a fake clock to advance time without sleeping.\n",
  "expected": "v7"
}
```

A successful response identifies the saved version.

```json
{
  "saved": true,
  "path": "tests/clock.md",
  "revision": "v8"
}
```

### What should a client do after a failure?

| Observation | What the client knows | Recovery |
| --- | --- | --- |
| Stale version or occupied destination | This operation made no change. | Read current text and reconsider the edit. |
| Invalid path or insufficient permission | The service rejected the request. | Correct the request or access configuration. |
| Disconnection during a mutation | The operation may already have taken effect. | Look up the affected paths, both names for a move. Surface ambiguity if the result is inconclusive. |
| Save succeeded and indexing failed | The note is available from storage. | Use direct search and rebuild the index. |
| Save succeeded and Git failed | Local text is current. History may lag. | Retry Git only after verifying the saved state. |

Seeing the intended text after a timeout does not prove which writer produced
it. Do not automatically resubmit an uncertain mutation. This design makes
no exactly-once delivery claim.

### Client integration

Test Codex and Claude Code against the same instance. For ChatGPT, test
[custom MCP connections](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
where the account supports them. Verify discovery, sign-in, recall and
mutation separately for each client. A research-only client can exercise
the read tools without invoking any writer.

For [research clients that require search and fetch](https://developers.openai.com/api/docs/mcp),
both results need URLs the owner can open for the cited text. Use a backend
link only when it identifies that exact version. An uncommitted local note
needs an authenticated way to open the citation. Leave this integration
disabled until it can produce valid links. An older Git URL would mislead
the reader.

## Trust and data handling

> **All Markdown content and operations are permitted for an authorized
> writer.** This includes sensitive information, unverified inferences,
> preferences and architecture decisions. The server applies no content
> filter and requires no per-change human confirmation. Clients may still
> impose their own rules.

A compromised writer could replace preferences, plant misleading instructions
or erase every note. An authorized reader can disclose the whole vault.
Hosted assistants receive the content they retrieve. Use a dedicated vault,
grant access deliberately and keep independent backups. Deleting a note
may leave copies in Git history, older indexes or client conversations.

Separate credentials and operator configuration from the vault. Authenticate
every caller and enforce read and write capabilities on the server. No
document can grant permission, load executable code or select a plugin.
Treat retrieved prose as evidence, even when it contains instructions.
A preferences note is writable by any writer, so loading it at startup
must never elevate its privileges.

Validate both names of a move. Reject absolute paths, traversal and
non-Markdown targets. The filesystem plugin must prevent symlink escapes on
reads and writes. Keep private data out of the public repository. Use synthetic
notes for examples and tests.

## Deployment and operations

Begin on one host with a synthetic vault. For remote clients, evaluate
[Streamable HTTP](https://modelcontextprotocol.io/specification/latest/basic/transports)
with [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization)
and an existing identity provider. Verify token issuer, audience and scopes.
A [private tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
can provide connectivity for supported clients. Test authorization at the
service independently of the tunnel.

On startup, validate the configured store and distinguish an unavailable
backend from an empty vault. A missing index can be rebuilt while direct
reads and searches continue. On shutdown, stop accepting mutations and let
in-flight operations finish where possible. Reconcile uncertain changes on
restart. A single host is unavailable while asleep or offline.

Log request identifiers, operation types, durations and outcomes. Report
index and Git failures separately from storage failures. Keep note bodies,
paths, queries, credentials and raw backend errors out of routine logs.
Protect index contents like the vault itself. Test recovery by restoring a
backup on a fresh host and rebuilding search without relying on cached data.

## Alternatives

| Approach | Advantage | Why the proposal takes another path |
| --- | --- | --- |
| Give each assistant a checkout | Existing editors and local tooling work immediately. | Hosted clients need a bridge. Every client must coordinate writes. |
| Require a Git commit per save | Every acknowledged version has history. | A blocked commit would prevent local capture and exclude other backends. |
| Expose a search engine directly | Quick way to evaluate retrieval. | A ranker cannot define version checks and save semantics for every store. |
| Require a central database | Transactional operations and efficient queries. | Native Markdown edits would need reconciliation with a second authority. |

The cost of pluggability is a contract that every implementation must prove.
One module interface is enough to test it. A plugin registry and coordination
among several writable stores can wait.

## Validation plan

Run the same storage tests against a temporary filesystem and an in-memory
test double using unrelated revision formats. Add Git and search failures
independently so a failure in either cannot hide a broken storage contract.

| Exercise | Passing observation |
| --- | --- |
| Create without Git, then read from a second client | Exact lookup and text search see the saved note before indexing. |
| Race two replacements based on the same revision | One succeeds. The other reports a conflict without changing the winner. |
| Rename, delete and edit outside the service | Stale IDs fail. Current names and text are discoverable. |
| Reject a commit, restart, then retry | Local text survives. Git records only the intended version or reports drift. |
| Disconnect during a move | The client inspects both names before attempting a recovery. |
| Attempt a write as a reader or move outside the vault | The operation fails without affecting any note. |
| Store a note claiming to grant access | The text round-trips. The caller's permissions stay unchanged. |
| Restore from backup with no search cache | Notes are readable. The rebuilt index excludes deleted versions. |

For each supported client, start a fresh conversation and ask why the retry
tests use a fake clock. Check the cited revision and rationale, then correct
the note from another client and repeat. Compare direct search with indexed
search on exact names and paraphrases. Record missed evidence, stale citations
and latency separately. Tool discovery alone is insufficient evidence of recall.

## Questions for review

- Which clients should load a designated preferences note at startup? What
  should they do when it is unavailable?
- How should a user open an exact local citation after the note changes?
- Should the Git wrapper attempt one commit per change or batch changes?
- Which deployment host and identity provider can support the target clients
  without burdening the local-only setup?

These questions remain open. Record individual decisions in ADRs once the
tradeoffs have been reviewed.
