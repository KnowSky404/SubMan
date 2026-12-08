# Codex Context - SubMan

## Default Development Workflow

SubMan adopts the [Manifest AI-Native Development Workflow](https://github.com/KnowSky404/Manifest/blob/6f387de5065b6ffc475908880362939185ff89d7/docs/AI_NATIVE_DEVELOPMENT_WORKFLOW.md)
at commit `6f387de5065b6ffc475908880362939185ff89d7`. Review baseline updates
explicitly. Use the self-contained gates below.

**Verified main base and isolated task branch → scoped local checks → atomic
commit and authorized PR → parallel CI and reviews → acceptance → authorized
rebase merge → verify main and clean up.** Release has separate authorization.

- Before editing, inspect cwd, branch, upstream, status and worktrees. Fetch
  `origin/main`, record its SHA, and create a dedicated worktree on a short-lived
  branch. Use an isolated clone if the original Git directory is read-only.
  Keep generated files, dependencies, local Worker/DO and browser state, and
  ports isolated. Preserve unrelated changes and keep unfinished tasks intact.
- Record objective, scope, acceptance, risk, authorization, base and branch
  in the PR or ignored `.task/task.md`. At milestones update head, stage,
  verification with inputs/results, review cycle and findings, acceptance,
  blockers and next action. Recover by reconciling this record with Git and
  GitHub. Keep sanitized handoff evidence in the PR and private data out.
- Inspect the diff and run affected local checks before an atomic Conventional
  Commit. Use CI for the full applicable suites. Reuse equivalent evidence when
  source, relevant base, toolchain, dependencies and configuration match.
  Run affected checks after changes or uncertainty. Link CI and review evidence
  in the authorized PR targeting `main`. Use a draft for early CI if useful.

### Risk and verification

Assign risk by behavior, blast radius, data and trust boundaries. Use the
highest level for mixed or uncertain changes. A change to this policy or a
critical CI or release control is R3.

| Risk | Examples | Verification and acceptance | Review cycles |
| --- | --- | --- | --- |
| R0 | Ordinary prose or comments | Diff, commands and links, docs check as applicable, fast CI | One independent code review pass, no discretionary cycles |
| R1 | Isolated CSS, copy, presentation | Scoped local checks and fast CI, browser or runtime checks where affected | Up to 2 |
| R2 | Feature, API, state, performance | Affected full suites in CI, relevant critical paths in isolated Worker/browser, brief rollback | Up to 3 |
| R3 | Auth, permissions, secrets, migration, integrity, CI/release gates | Full affected suites, additional independent local review or Owner-approved equivalent, isolated critical and failure paths, explicit compatibility/recovery/rollback | 3 before Owner arbitration |

All PRs require `CI / verify` for the tested integration and completed independent
code review for the current head. Security-relevant changes and all R3 tasks
also require security review. Keep every platform-required check and approval.
SubMan uses the local Worker/DO and synthetic browser fixtures for candidate
acceptance. If they cannot prove a material boundary, record the gap and get
approval for equivalent isolated acceptance.
Use no shared PRE/production resources or real data for tests.

### Review and completion

- Start CI and independent reviews in parallel. Review the complete diff from
  the verified target base to the current HEAD. Code review may use
  `codex review --base <target-ref>` or an equivalent reviewer or tool. Security
  review must cover the affected trust boundaries. Reuse completed evidence
  only for the same base, HEAD and scope. Verify the actual platform requirements
  and record the reviewer or tool, base, HEAD, type, completion time and findings.
  A reaction or CI status alone does not establish completion.
- Batch fixes for blocking findings. Review correctness and trust boundaries,
  leaving deterministic checks to CI. P0/P1 block. P2 blocks if acceptance,
  safety or risk requires it. P3 and suggestions normally permit deferral.
  Record a fix and its evidence, a reasoned false positive, or a deferral with
  rationale and follow-up where useful. Triage credible extra reviews too.
  Count parallel reviews as one cycle across sessions. At the limit, send
  unresolved blockers, evidence and options to the Owner before continuing.
  Missing reviews and unresolved blockers prevent merge.
- A PR is ready when acceptance, current checks and reviews, finding
  dispositions and applicable rollback/acceptance evidence are complete.
  Record implementation complete, ready for merge, merged, ready for release,
  deployed and production verified as distinct states. Stop review on
  equivalent inputs once gates pass.
- Require authorization for push, PR, merge, direct main updates, Wiki
  publication, deployment and migrations. Keep permissions scoped to the
  specific action. Production uses a manual main dispatch for the exact
  integrated SHA with successful full push CI, production environment
  authorization and release preflight. Compare runtime/build inputs with the
  deployed candidate to avoid redundant releases. Record actual version,
  smoke results and recovery actions when applicable.

### Rebase Merge and Cleanup

1. Before an authorized merge, verify the target `main`, PR head, commits/files,
   mergeability, required checks, and completed current-head reviews. Default to
   `gh pr merge <PR> --rebase --match-head-commit <VERIFIED_HEAD_SHA>` unless the
   user specifies another strategy. Do not use `--admin` to bypass gates. A queue
   or auto-merge request is not a completed merge; wait for actual `MERGED` state.
2. Record PR URL, original head, and merge SHA. Fetch `origin/main` and verify it
   contains the merge SHA and all task changes. Rebase rewrites commit identities;
   use the PR merge record plus patch/content comparison, such as `git range-diff`
   of the original and rebased ranges. Original-head ancestry alone is inadequate.
   Confirm successful full main CI on the integrated SHA. Repeat affected
   acceptance if integration changes relevant inputs.
3. Sync the original checkout with `git merge --ff-only origin/main` only if it
   is on `main`, clean, and can fast-forward. Preserve a dirty/diverged checkout
   and report it without reset, stash, or automatic rebase. Independently safe
   cleanup of a verified merged task may still proceed.
4. After a verified authorized merge, clean up this task by default unless the
   user requests retention. Verify task branches still point to the merged PR
   head with no new commits. Check staged, unstaged, untracked, and valuable
   ignored files; preserve private configuration and validation evidence, and
   stop temporary services. Retain a separate task clone if it contains evidence
   or unsaved work. From a retained checkout, use
   `git worktree remove <PATH>` without `--force`, then `git branch -d <BRANCH>`.
   Never remove the main checkout or another task's worktree.
5. Delete a remaining remote task branch only with an explicit lease pinned to
   the verified merged PR head:
   `git push --force-with-lease=refs/heads/<BRANCH>:<VERIFIED_HEAD_SHA> origin :refs/heads/<BRANCH>`.
   This permits conditional deletion, not history overwrites. Do not use
   unconditional `--delete` or `--force`. If absent, record it; if the lease fails,
   preserve the branch and report it without retrying against an unmerged head.
6. If local `-d` refuses only because rebase changed ancestry, `-D` is permitted
   only after proving PR `MERGED`, merge SHA in main, unchanged task head, and
   equivalent patches/content. A successful `-d` alone is not integration proof.
   Unsaved files, unmerged commits, another worktree using the branch, or a user
   retention request stop the affected cleanup. Report PR URL, final SHA,
   validation, main sync, cleanup, and remaining blockers. Merge/cleanup do not
   deploy production.

Commands and examples: [development guide](docs/wiki/Development.md).

## Product

SubMan manages VLESS, VMess, and related proxy resources. The sole business
data source is one private GitHub Gist described as `SubMan-Data`. A browser
device retains one binding; there is no Workspace list, switching, local business
mode, business JSON backup/restore, manual synchronization, local push, merge,
force overwrite, or bind-only workflow.

Startup must load the latest cloud document before enabling business edits.
Every valid change requires authentication and an initialized automatic binding,
is journaled transactionally, sends immediately, and reports success only after
cloud confirmation. Pending or blocked changes prevent additional business edits.
Browser caches, retry journals, and retained historical queues are technical
recovery state and must not become an alternative source of business authority.

SvelteKit runs on Cloudflare Workers. One SQLite-backed `WorkspaceCoordinator`
Durable Object serializes every mutation to the bound Gist. The public Server API
contract remains unchanged and discovers its target independently of the browser.

## Workspace Invariants

- `subman.json` is the authoritative Workspace Schema V2 document.
- One coordinator is addressed by `workspaceId = "gist:" + gistId`.
- The coordinator is the only runtime component allowed to create, replace, or
  mutate `subman.json`.
- Browser pages and Server API routes submit revisioned mutation envelopes; they
  never PATCH the configuration file directly.
- Generated output and the corresponding Workspace document update use the same
  Gist PATCH.
- Tombstones prevent ordinary upsert and reconcile operations from reviving a
  deleted ID.
- Browser retries reuse the original mutation ID.
- GitHub tokens are request-scoped coordinator arguments. They are excluded from
  mutation envelopes, IndexedDB, diagnostics, logs, and Durable Object SQLite.

Reserved Gist files are:

- `subman.json`
- `subman.v1.backup.json`
- `subman.bootstrap.json`

## Browser Persistence

Browser business state uses the `subman-workspace` IndexedDB database, schema
version 1. Its single transactional root contains the validated snapshot,
Workspace binding and baseline, per-Workspace mutation queues, retry and blocked
metadata, dispatcher leases, quarantine metadata, and migration evidence.
Business actions commit the cache, binding, and original mutation atomically
before Svelte memory is updated, then immediately await cloud delivery. Do not add another browser storage path or bypass the
`WorkspacePersistence` boundary.

`WorkspaceActionHandle.submitted` means only that synchronous validation accepted
the request and created its asynchronous task. Only `completion` reports the
authoritative operation outcome, and only `remote-committed` permits success
or draft finalization; local durability is technical delivery evidence. Pages must await it before clearing a form,
closing an editor, ending a destructive-action loading state, or reporting a
save. The shared operation presenter is the sole interpretation boundary for
durable, queued, peer-owned, retrying, blocked, rejected, uncertain, and remote
results; stores return structured results and do not own operation toasts.

Initialization migrates these legacy keys without writing new business state to
them:

- `subman:state:v1`
- `subman:workspace-state:v2`
- `subman:workspace-mutation-queue:v1`

Migration progresses through `not-started`, `copied`, `validated`, and
`confirmed`. Unsupported IndexedDB, quota, upgrade, transaction, or corrupt-data
failures enter a fail-closed repair state; they never fall back to split
localStorage writes. Corrupt records retain separately inaccessible raw data and
safe quarantine metadata. Diagnostics never read or export quarantine contents.

GitHub authentication remains outside that database:

- Session-only is the default and uses `sessionStorage`.
- Persistent storage uses `localStorage` only after explicit user opt-in.
- Persistent browser storage does not protect a token from active XSS.

## Delivery And Repair

- Queue order and `expectedRevision` are preserved per Workspace. Active and
  orphan Workspace queues remain visible to repair tooling.
- Discard and repair operate on a complete Workspace queue. Never remove only
  the head unless the remaining revisions are atomically rebased or replaced by
  an explicit reconcile. Rebind and repair transactions must reject changing an
  active binding to another Gist. Preserve historical orphan queues without
  restoring Workspace switching.
- A user-confirmed **Reset this device** is a separate recovery operation. It
  atomically clears the current binding, cached business snapshot, and complete
  active queue, while preserving historical orphan queues, quarantined evidence,
  and the monotonic fencing counter. It must reject changed state and an active
  dispatcher lease. Reset never writes to GitHub; only a subsequent explicit
  connection may run unbound discovery or initialize an empty Workspace.
- Cloud refresh uses compare-and-swap checks so a concurrent edit cannot be
  silently discarded. Ordinary cloud reload requires confirmation before
  discarding the complete active queue and loading the latest original document.
  Stale reads or dispatchers must not restore a binding abandoned by device reset,
  including when cross-tab notifications are unavailable.
- One dispatcher owns a persisted lease with an owner ID, monotonically allocated
  fencing token, expiry, and heartbeat. Web Locks and BroadcastChannel are
  optional coordination aids, not correctness boundaries.
- Retryable upstream failures use persisted bounded exponential backoff with
  jitter and honor safe GitHub retry timing. Authentication and explicit Retry
  actions reset only eligible retry state.
- Busy/stale peers, deferred delivery, and retryable upstream failures are safe
  nonterminal outcomes while the original mutation remains durable. Re-read
  IndexedDB before classifying them, preserve the mutation ID, and never present
  them as a final publish failure.
- Only `remote-committed` proves Workspace publication. A post-commit cache read,
  lease release, or broadcast failure cannot turn a durable commit into a
  pre-persistence rejection; recover from IndexedDB or return acknowledgement
  uncertainty.
- A normal stale binding is a bounded concurrent-update/rebase case, not corrupt
  storage. Refresh the persistent record and replay the intent against the latest
  snapshot before retrying once.
- `state-conflict`, `domain-conflict`, `auth-required`, `queue-corruption`,
  `operator-repair`, `retryable-upstream`, `permanent-upstream`, and
  `invalid-request` are distinct dispositions. Unknown failures fail closed.
- Local overwrite and merge are not browser workflows. Retained internal
  reconcile compatibility must remain tombstone-aware: timestamps never grant
  overwrite authority and ordinary upsert/reconcile cannot restore deleted IDs.

## Migration And Recovery

- Browser connection to recognized V1 data requires an explicit migration
  preview and confirmation. Unbound setup may inspect an explicit original Gist
  ID; ambiguous discovery requires that ID. Bound startup and reconnection must
  read only the original Gist, never choose or create another one. Legacy checks
  require an explicit ID and do not create a Gist. A deliberate device reset may
  remove the binding before a new connection; it must prevent legacy storage from
  restoring the abandoned binding or uploading the old cache.
- `workspace.migrate` is an internal, source-hash-checked browser mutation. It
  preserves the original Gist, output bytes, filenames, and publication metadata;
  it does not regenerate or republish outputs. Pending/repair evidence must be
  resolved first, and only `remote-committed` completes migration.
- The coordinator migrates V1 `subman.json` on the first accepted mutation.
- The first V1 migration creates an immutable, byte-exact
  `subman.v1.backup.json`; a mismatching existing backup stops migration.
- Corrupt browser records are quarantined as metadata plus inaccessible raw
  storage. Diagnostics never export quarantine contents.
- Diagnostics contain only counts, safe Workspace/revision/mode metadata,
  mutation identity plus payload byte length/hash, retry/disposition metadata,
  and quarantine key/bytes/time. Raw payloads, messages, stacks, documents,
  outputs, and credentials are excluded.
- Tombstone compaction and processed-mutation pruning require a separate protocol
  design and must not be implemented as time-based deletion.
- Historical business exports (`kind: subman-business-configuration`) and the
  offline V1 conversion tool are operator recovery artifacts. Do not restore a
  browser business JSON import/backup path, replace `subman.json` with an export,
  or treat diagnostics as business-data recovery.

## Key Areas

- Browser persistence and dispatch:
  - `src/lib/stores/app.ts`
  - `src/lib/workspace-cloud-status.ts`
  - `src/lib/workspace-cloud-session.ts`
  - `src/lib/workspace-operation-result.ts`
  - `src/lib/workspace-operation-presenter.ts`
  - `src/lib/workspace-queue-metrics.ts`
  - `src/lib/workspace-mutation-queue.ts`
  - `src/lib/workspace-mutation-sync.ts`
  - `src/lib/workspace-mutation-sync-browser.ts`
  - `src/lib/workspace-persistence.ts`
  - `src/lib/workspace-sync-state-machine.ts`
  - `src/lib/workspace-sync-status.ts`
- Workspace protocol:
  - `src/lib/workspace-document.ts`
  - `src/lib/workspace-mutation.ts`
  - `src/lib/workspace-data.ts`
  - `src/lib/workspace-merge.ts`
  - `src/lib/workspace-limits.ts`
- Discovery, migration, and file ownership:
  - `src/lib/workspace.ts`
  - `src/lib/workspace-settings-controller.ts`
  - `src/lib/workspace-browser-session-v2.ts`
  - `src/lib/workspace-file-inventory.ts`
  - `scripts/audit-workspace.ts`
  - `docs/legacy-workspace-migration.md`
- Coordinator and GitHub gateway:
  - `src/lib/server/workspace-coordinator.ts`
  - `src/lib/server/workspace-coordinator-core.ts`
  - `src/lib/server/workspace-coordinator-journal.ts`
  - `src/lib/server/workspace-gist.ts`
  - `src/lib/server/api/bounded-json.ts`
- Security and diagnostics:
  - `src/lib/workspace-diagnostics.ts`
  - `src/hooks.server.ts`
- UI:
  - `src/routes/auth/+page.svelte`
  - `src/routes/gists/+page.svelte`
  - `src/routes/nodes/+page.svelte`
  - `src/routes/aggregate/+page.svelte`
  - `src/routes/exports/+page.svelte`

## Commands

Use Bun 1.3.14 (the packageManager and CI version) for package management and
scripts. `test:sing-box` requires Docker; E2E requires installed Chromium.

```bash
bun install --frozen-lockfile
bun run docs:check
bun test
bun run test:sing-box
bun run check
bun run lint
bun run test:cf
bun run test:e2e
bun run deploy:check
```

Use `bun add`, `bun add -d`, and `bun remove` for dependency changes.
`check` includes generated Worker type verification. After binding/config
changes, use `bun run generate:worker-types` and keep its reproducibility check
green. Vite is for UI iteration; use `dev:cf` for Worker/DO runtime evidence.

## Delivery Rules

- Follow `DESIGN.md` for UI behavior and styling.
- Keep code identifiers and comments ASCII.
- Add behavior tests before changing established protocol behavior.
- Commit each independent feature, UI change, refactor, or bug fix immediately
  after applicable verification with an atomic Conventional Commit in its task
  worktree. Follow the risk and verification gates above for local checks.
- Keep README concise. Maintain detailed guides in the bilingual Wiki sources
  indexed by `docs/wiki/Home.md`; record changes in both `docs/wiki/Changelog.md`
  and `docs/wiki/Changelog.zh-CN.md`. Run `bun run docs:check` before committing.
  `bun run wiki:build` only renders pages; Wiki publication needs authorization.
  Keep dated design evidence in `docs/archive/` and source artwork in `docs/assets/`.
- Do not add another `subman.json` writer or weaken revision, tombstone,
  Workspace identity, backup, request-hash, or idempotency checks.
- Do not log credentials, raw mutation payloads, full outputs, or full Workspace
  documents.
- Enforce byte/count limits on new or edited values while allowing unrelated
  changes to preserve oversized legacy fields. Tombstone thresholds are
  observability warnings, not permission to compact them.
- Preserve the response security-header contract, including CSP and
  `frame-ancestors`; keep the first-paint theme script compatible with that CSP.
- When a public API route, request/response type, error mapping, limit, header,
  or authentication rule changes, update `docs/api/openapi.yaml`,
  `docs/api/server-api.md`, the README quick starts, and
  `docs/agents/subman-skill/references/server-api.md` in the same scope. Keep the
  OpenAPI contract test green.
- Keep `/api/workspaces/:workspaceId/mutations` documented as an internal browser
  protocol. Do not advertise it as a supported third-party integration surface.
- By default, do not deploy, run `wrangler deploy`, access or mutate a real Gist,
  push commits, create releases, or use production secrets. Those operations
  require explicit user authorization.

## Design References

- `docs/archive/specs/2026-10-23-single-cloud-workspace-design.md`
- `docs/archive/specs/2026-07-22-workspace-v2-coordinator-design.md`
- `docs/workspace-v2-operations.md`
- `docs/archive/plans/2026-07-23-workspace-v2-hardening.md`
