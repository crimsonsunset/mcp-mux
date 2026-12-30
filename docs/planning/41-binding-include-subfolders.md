# Workspace bindings that cover subfolders and worktrees

**Last Updated:** Dec 30, 2026
**Status:** Planned, not built.
**Branch:** `feature/41-binding-include-subfolders`
**Issue:** [mcp-mux#41](https://github.com/crimsonsunset/mcp-mux/issues/41)
**Depends on:** the worktree to main checkout fallback (#29, shipped)

## Flow state

| Field | Value |
|---|---|
| Gate | 2 (plan ready) |
| Ticket | mcp-mux#41 |
| Branch | feature/41-binding-include-subfolders |
| Repos | mcp-mux |
| Isolation | worktree |
| Worktrees | /Users/joe/Desktop/Repos/Personal/mcp-mux/.worktrees/41 |
| Base | origin/main @ b7135c55 |
| QA mode | lets-qa (UI, admin API and DB) |
| Gates | all |
| Plan review | BLOCKED after 2 rounds by gpt-6.1-terra (12 accepted, 2 rejected, 0 open), overridden at Gate 2 |
| Plan SHA | 3be181639692 |
| Updated | 2026-12-30 |

## Plan review

Reviewer: gpt-6.1-terra · Rounds: 2 · Verdict: BLOCKED · Dropped: hallucinated 0

The fixes for round 2 are in the plan but were not reviewed again (two-round cap).

| # | Sev | Finding | Disposition |
|---|---|---|---|
| 1 | blocker | `Any` on an install with no machine identity lets a parent from another machine spread | accepted: new `NoIdentity` tier, parents must have no machine and be shared or the caller's own, test added |
| 2 | blocker | Coverage has no client or Space lock, so it cannot decide prompts | accepted: defined as a page preview, the session event always wins. Round 2 held it (a missed event leaves no prompt): rejected, exact bindings rejected by a lock have the same gap today. Listed under Out |
| 3 | blocker | `already_bound` could be returned for a bundle outside the caller's Space | accepted: only a binding in the caller's Space counts, and the other-Space row case is specified |
| 4 | major | A per-root lookup could let a parent beat another root's exact binding | rejected: `feature_set_resolver.rs` returns `PendingRoots` when more than one existing root is left, so lookup only ever gets one root. Now stated in the plan |
| 5 | major | A remote path equal to a local worktree path maps to the local checkout | rejected: shipped behavior, not added here, and machine scope still filters the rows. Listed under Out |
| 6 | major | A client-specific machine row beats the shared row the bind tool writes | accepted: the tool edits the row the caller resolves to |
| 7 | major | Recomputing the seed after approval can write something the user did not approve | accepted: approval lists the copied bundles, a change aborts the write. Round 2 held it: the row's id and contents are now compared too. An atomic write is rejected, no binding edit in the app has one |
| 8 | major | Prompting for the main checkout cannot fix a worktree whose own binding is locked out | accepted: the prompt uses the bind target rule. Round 2 held it (create mode refuses the existing row): accepted, the panel opens that row in edit mode |
| 9 | major | "No tools" is wrong, built-in servers still apply | accepted: label and hint reworded |
| 10 | major | Rootless clients do not end Unbound when a binding is locked out | accepted: consequence reworded, test added |
| 11 | major | The bind tool both appends to the resolved row and creates a machine row over a global one | accepted: writable row and seed row are now separate |
| 12 | major | Coverage cannot promise resolver parity without client and Space lock | accepted: Phase 4 outcome limited to equal inputs |
| 13 | major | Clear-unmapped does not say how coverage reaches both runtimes, or which machine | accepted: callers compute it, any machine counts |
| 14 | major | Tier table misses a signed-in client with a header and no registered machine | accepted: row added |

---

## Overview

A binding matches one exact folder. Binding `~/work/client` does nothing for `~/work/client/app` or for a worktree of `app`, so those sessions land on Unbound with no backend tools, and the prompt offers to bind the throwaway worktree path.

This adds an opt-in "include subfolders" setting per binding. An unbound folder then uses its nearest opted-in parent. Prompts and the bind tool target a worktree's main checkout instead of the worktree.

This is not a Project entity, and project links (`project_link_id`, `git_remote_url`) still only group cards.

## Decisions

| # | Question | Decision | Why |
|---|---|---|---|
| 1 | Opt-in or default? | `include_subfolders` per binding, default off | A binding on `~/repos` must not hand its tools to everything below it. Existing rows keep today's behavior |
| 2 | Lookup order | Exact folder, then main checkout, then nearest opted-in parent | Most specific wins. The first two steps are today's behavior |
| 3 | Nearest parent vs machine scope | Nearest folder wins. Machine order only breaks ties on the same folder | Joe, Gate 1 |
| 4 | Parent binding not opted in | Invisible to inheritance, even when it is the better-scoped row on that folder | One rule: filter on opted-in first, then pick the folder, then the scope |
| 5 | Worktrees | Only the main checkout's parents count, wherever the worktree lives | Joe, Gate 1. A worktree in `/tmp` must not pick up tools its repo would not get |
| 6 | Merge or replace | An exact binding replaces the parent's bundles | Matches how exact bindings work now |
| 7 | Opting one folder out | An exact binding with no bundles. Built-in servers still apply, as for any empty binding today. It blocks that folder and its worktrees. With "include subfolders" on, it blocks the whole subtree | Joe, Gate 1 (both mechanisms). Storage and the Tauri command already allow it, the web admin and the panel do not |
| 8 | `mcpmux_bind_current_workspace` while inheriting | Create an exact child holding the inherited bundles plus the new one | Joe, Gate 1. Without the seed, asking for one more bundle would drop all the inherited ones |
| 9 | Which folder the bind tool and the prompt target for a worktree | The main checkout, unless the worktree already has its own binding | Issue proposal 3. A worktree's own binding always wins lookup, so editing the main checkout would not help it |
| 10 | Bundle already inherited | The bind tool returns `already_bound: true` and writes nothing, but only when the covering binding is in the caller's Space | It is already active, so no child and no prompt |
| 11 | Seeded child's `include_subfolders` | Off | Opt-in stays a human choice |
| 12 | UI for inheriting folders | Listed inside the covering binding's card | Joe, Gate 1 |
| 13 | Who computes coverage for the UI | The backend, through one new read command | Worktree detection reads `.git` files, which the web admin cannot do. It also keeps one copy of the rules |
| 14 | Shipping | One PR | Joe, Gate 1 |

Consequences worth knowing:

- An inherited binding outside a client's locked Space is ignored, same as an exact one, and the lookup does not move on to a farther parent. A client that reports roots is then Unbound. A rootless client that declared its root still falls through to the basename match and its grants, as today.
- An inherited binding beats a Space base directory, same as an exact one.
- For rootless clients that declare a root, inheritance runs before the repo-name (basename) match.

## Scope

**In:** everything the issue proposes, plus the web admin accepting empty bindings, and "Clear unmapped" keeping covered folders.

**Out:**

| Item | Reason |
|---|---|
| Project entity, project links choosing tools | Ruled out in [`cross-machine-project-linking.md`](./cross-machine-project-linking.md) and in the issue |
| Worktrees on a remote (tunneled) machine | The gateway cannot read that disk, so it sees a plain folder. A worktree inside its repo still inherits by path. One stored elsewhere uses its own parents |
| A session opened in a subfolder of a worktree | `main_checkout_root` only checks the root itself, so this is treated as a plain folder. Documented as a limit |
| A remote path that is also a local worktree path | Shipped behavior of the main checkout step. Machine scope still limits which bindings that caller can match |
| Prompt missed while the page was closed, for a folder whose binding a Space lock rejects | The page treats a bound folder as mapped and does not open the panel. Exact bindings have this gap today, inherited ones will share it. The folder still shows on the page and can be opened by hand |
| Bindings saved under a symlinked path | Existing limit of `git_worktree.rs`, which returns canonical paths |
| Space base directory scoping for external worktrees | Separate feature, unchanged |

## Architecture

### Lookup

New module `crates/mcpmux-gateway/src/services/binding_lookup.rs`, used by the resolver, both effective-features endpoints, the coverage command and the bind tool:

```rust
pub enum ScopeTier {
    Machine(Uuid),
    Global,
    /// Installs with no machine identity. Exact steps accept any row, as today.
    /// The parent step accepts only rows with no machine that are shared or the caller's own.
    NoIdentity,
    /// UI calls with no machine: every row.
    Any,
}

pub enum CoveredVia { Exact, MainCheckout, Parent }

pub struct Coverage {
    pub binding: WorkspaceBinding,
    pub via: CoveredVia,
}

/// Exact folder, then main checkout, then nearest opted-in parent.
pub fn find_covering_binding(
    bindings: &[WorkspaceBinding],
    root: &str,
    main_checkout: Option<&str>,
    tiers: &[ScopeTier],
    client_id: Option<&str>,
) -> Option<Coverage>
```

It is pure: callers load `binding_repo.list()` once and call `main_checkout_root` themselves, so precedence is unit-testable without a database or a disk.

Parent step:

1. Start from `main_checkout` when there is one, else `root`.
2. Keep path bindings with `include_subfolders` whose folder strictly contains the start (`path_is_within`, whole segments).
3. Drop rows no tier accepts for this caller.
4. Take the longest folder. Among its rows, take the first tier that matches.

The resolver turns today's order into tiers once, for all three steps:

| Caller | Tiers |
|---|---|
| Header machine, anonymous or equal to the client's registered machine | header, global |
| Header machine that disagrees with the registered one | header, global, registered, local |
| Header machine, signed-in client with no registered machine | header, global, local |
| No header | registered, local, global |
| No local machine identity | the above, then `NoIdentity` |
| UI call with `machine_id` | that machine, global |
| UI call without | `Any` |

`Machine` prefers a row scoped to the calling client over the shared machine row, as `find_exact_for_machine` does. `NoIdentity` is stricter for parents so another machine's binding, or another client's private one, never spreads through a folder.

The lookup takes one root. The resolver returns `PendingRoots` when more than one real root is left, so it never looks up several at once.

### Coverage command

`list_reported_root_coverage(machine_id?)`, Tauri and `GET /api/v1/workspaces/reported-roots/coverage`:

```json
[{ "root": "/w/client/app/.worktrees/T-1",
   "main_checkout": "/w/client/app",
   "binding_id": "…",
   "via": "parent" }]
```

`binding_id` and `via` are null when nothing covers the root. `list_reported_workspace_roots` keeps its shape.

This is a preview for the Workspaces page, per folder and machine. It does not know the client or its Space lock. It only decides nesting and whether the page opens the panel by itself for an unbound root. `WorkspaceNeedsBinding` comes from the real session resolution, and the UI always honors it, even for a folder the preview calls covered.

### Bind tool

`find_existing_binding_for_bind` uses `find_longest_prefix_match` when there is no machine identity. For a child of a bound folder that returns the parent, so today the tool edits the parent. It becomes an exact match, and `find_longest_prefix_match` is deleted because nothing else calls it.

1. Target: the root if it has its own binding, else its main checkout, else the root.
2. Writable row on the target. With a machine: this client's row for that machine, else the shared row for that machine, never the global row. Without one: the same scope as today, exact folder only. Today the tool skips the client's own row, which can leave the new bundle inactive. If there is a writable row, append to it.
3. If that row is in another Space, today the tool moves it to the caller's Space. That stays, but the approval text says so, and `already_bound` is never returned for it.
4. No writable row: find what covers the target now (a global row on the same folder counts), counting only a binding in the caller's Space. If it already has the bundle, return `already_bound`. If not, create the child with the covering bundles plus the new one. A covering binding in another Space is not used as a seed.
5. The approval names the target folder and the inherited bundles being copied. After approval steps 1 to 4 run again. If the target, the writable row's id, Space or bundles, or the copied bundles changed, nothing is written and the tool asks the agent to retry. The recheck and the write are not one transaction, same as every other binding edit in the app.

So a machine-scoped bind over a global binding on the same folder creates a machine row seeded from the global one and leaves the global row alone. Today that creates a machine row holding only the new bundle, which hides the global ones.

### Prompt

`WorkspaceNeedsBinding.workspace_root` carries the bind target (Decision 9): the main checkout for a worktree, or the worktree itself when it has its own binding that a Space lock rejected. The event shape does not change. Dismissing it once then covers every worktree of that repo. A dismissal already saved on the worktree path is still honored.

### Schema

```sql
-- 044_workspace_binding_include_subfolders.sql
ALTER TABLE workspace_bindings ADD COLUMN include_subfolders INTEGER NOT NULL DEFAULT 0;
```

No index: the table is small and every lookup already reads all of it.

Write inputs take `include_subfolders: Option<bool>`. Missing means off on create and unchanged on update, so an older caller cannot turn it off by accident.

## Files to create

| File | Purpose |
|---|---|
| `crates/mcpmux-storage/src/migrations/044_workspace_binding_include_subfolders.sql` | New column |
| `crates/mcpmux-gateway/src/services/binding_lookup.rs` | Shared lookup and its unit tests |
| `tests/ts/components/WorkspacesInherited.test.tsx` | Nesting, no auto-open, empty save, checkbox |

## Files to modify

| File | Change |
|---|---|
| [`workspace_binding.rs`](../../crates/mcpmux-core/src/domain/workspace_binding.rs) | `include_subfolders` on the struct and constructors |
| [`repository/mod.rs`](../../crates/mcpmux-core/src/repository/mod.rs) | Delete `find_longest_prefix_match`, fix the matching docs |
| [`database.rs`](../../crates/mcpmux-storage/src/database.rs) | Register 044, version assert 44 |
| [`workspace_binding_repository.rs`](../../crates/mcpmux-storage/src/repositories/workspace_binding_repository.rs) | Read and write the column |
| [`services/mod.rs`](../../crates/mcpmux-gateway/src/services/mod.rs) | Export the new module |
| [`feature_set_resolver.rs`](../../crates/mcpmux-gateway/src/services/feature_set_resolver.rs) | Build tiers, call the shared lookup |
| [`bind_workspace.rs`](../../crates/mcpmux-gateway/src/services/meta_tools/bind_workspace.rs) | Target, seeding, approval text, tool description |
| [`handler.rs`](../../crates/mcpmux-gateway/src/mcp/handler.rs) | Prompt for the main checkout, check both dismissals |
| [`command_bridge/read.rs`](../../crates/mcpmux-gateway/src/admin/command_bridge/read.rs) | Response field, effective features, coverage |
| [`command_bridge/write.rs`](../../crates/mcpmux-gateway/src/admin/command_bridge/write.rs) | Body field, allow empty bundles, clear-unmapped keeps covered roots |
| [`handlers/read.rs`](../../crates/mcpmux-gateway/src/admin/handlers/read.rs), [`router.rs`](../../crates/mcpmux-gateway/src/admin/router.rs) | Coverage route |
| [`commands/workspace_binding.rs`](../../apps/desktop/src-tauri/src/commands/workspace_binding.rs), [`lib.rs`](../../apps/desktop/src-tauri/src/lib.rs) | Same changes on the Tauri side, register the command |
| [`workspaceBindings.ts`](../../apps/desktop/src/lib/api/workspaceBindings.ts), [`workspaces.routes.ts`](../../apps/desktop/src/lib/backend/data/fetch-api.routes/workspaces.routes.ts) | Types, `toInput`, coverage call |
| [`bindingPanelStore.ts`](../../apps/desktop/src/stores/bindingPanelStore.ts) | Optional covering binding to prefill from |
| [`workspace-binding-form.helpers.ts`](../../apps/desktop/src/features/workspaces/workspace-binding-form.helpers.ts) | Field in `buildBindingPayload` and `sameBindingInput`, or autosave drops it |
| [`workspace-binding-panel.component.tsx`](../../apps/desktop/src/features/workspaces/workspace-binding-panel.component.tsx) | Checkbox, allow no bundles, "Inherited from" line |
| [`WorkspacesPage.tsx`](../../apps/desktop/src/features/workspaces/WorkspacesPage.tsx) | Nest covered roots, auto-open rules, search |
| [`WorkspaceSetupWizard.tsx`](../../apps/desktop/src/features/workspaces/WorkspaceSetupWizard.tsx) | Do not offer covered roots as unbound |
| [`locales/en/workspaces.json`](../../apps/desktop/src/locales/en/workspaces.json) | Strings |
| [`feature_set_resolver.rs` tests](../../tests/rust/tests/integration/feature_set_resolver.rs), [`meta_tools.rs` tests](../../tests/rust/tests/integration/meta_tools.rs), [`migrations.rs` tests](../../tests/rust/tests/database/migrations.rs) | New cases. The rollback test also drops the 044 column |
| [`admin-transport.test.ts`](../../tests/ts/admin-transport.test.ts), [`admin-api-mock.ts`](../../tests/e2e/helpers/admin-api-mock.ts), [`tauri-api.ts`](../../tests/e2e/helpers/tauri-api.ts) | New route and field |
| [`cursor-workspace-bridge.md`](../manual/cursor-workspace-bridge.md) | "Git worktrees" section |

## Phasing

### Phase 1: Store the setting

Size: small.

- Migration 044, struct field, repository read and write
- `include_subfolders` on the Tauri and admin inputs and responses
- Admin accepts empty `feature_set_ids`

**Outcome:** a repository test round-trips the flag through create and update, an old database migrates with every row off, and an update without the field keeps the stored value. The existing resolver tests pass untouched.

### Phase 2: Resolve through parents

Size: medium. The core of the ticket.

- `binding_lookup.rs` with unit tests
- Resolver builds tiers and uses it for all three steps
- Integration tests: nearest parent, exact and main checkout beating a parent, a parent not opted in, `client` vs `client-old`, nearer global vs farther machine-scoped, machine tie on one folder, header with no registered machine, another client's private parent, another machine's parent on an install with no machine identity, nested repo worktree, external worktree under an opted-in folder its repo is not in, empty child, empty child covering its subtree, locked Space for a roots-capable and a rootless client

**Outcome:** a session in `client/app/.worktrees/T-1` resolves to the bundles on an opted-in `client`. With the flag off the same session is Unbound. `no_inheritance_child_of_bound_parent_falls_back_to_default` still passes unedited.

### Phase 3: Bind tool and prompt

Size: medium.

- Target, seeding and `already_bound` rules, exact lookup, delete `find_longest_prefix_match`
- Prompt and dismissal use the main checkout

**Outcome:** `meta_tools.rs` tests show that binding from an inheriting folder creates a child with parent bundles plus the new one and leaves the parent row unchanged, with and without a machine identity. Binding from a worktree writes the main checkout. A bundle that is already inherited asks for no approval, but one inherited from another Space does. A parent edited during approval aborts the write. A client-specific machine row is the one updated. An unrelated unbound folder still emits `WorkspaceNeedsBinding`, and a covered one does not.

### Phase 4: Coverage for the UI

Size: small.

- Coverage command on both transports
- Both effective-features endpoints use the shared lookup and return `inherited_from` (the covering folder, or null)
- Clear-unmapped keeps any root covered under any machine, matching how it treats exact bindings today. The Tauri command and the admin bridge compute that list and pass it in, so the `clear_unmapped_reported_roots` runtime signature does not change

**Outcome:** the Tauri command and the admin route return the same binding for the same root and machine. It equals the resolver's pick for a caller on that machine with no client-specific row and no Space lock. Clearing unmapped roots leaves a covered worktree in the list.

### Phase 5: Panel and Workspaces page

Size: medium.

- "Include subfolders and worktrees" checkbox, hidden for client-id mappings
- Saving with no bundles is allowed. The button reads "Save with no bundles" and a hint says this folder will not inherit any, and that built-in servers still apply
- Covered roots with no binding of their own are listed in the covering card, which counts as live. Clicking one opens the panel on that folder, prefilled with the inherited Space and bundles
- The page's own auto-open skips covered roots and targets the main checkout for worktrees. A `WorkspaceNeedsBinding` event opens the panel as it does now, covered or not
- When the prompted folder already has a row for the client's machine (a Space lock rejected it), the panel opens that row in edit mode. Create mode would be refused as a duplicate
- Search matches nested roots, the setup wizard skips covered ones

**Outcome:** component tests show a covered worktree inside its parent's card with no card of its own and no prompt, an uncovered folder still prompting, a prompt for an already bound folder opening in edit mode, and the checkbox surviving autosave.

### Phase 6: Docs and full check

Size: small.

- Rewrite "Git worktrees" in the bridge doc: order, opt-in, opting out, external worktrees, limits
- Run the CI jobs locally: fmt, clippy, check, nextest (lib and integration), doc tests, typecheck, lint, vitest, Playwright web suite

**Outcome:** every command above passes in the worktree.

## Acceptance criteria

| AC | Proven by |
|---|---|
| New worktree of a repo under an opted-in folder gets its tools with no prompt | Phase 2 and 3 tests, then live in QA |
| Unrelated unbound folder still prompts | Phase 3 and 5 tests, QA |
| Bindings not opted in behave as now | Existing tests unedited, Phase 2 |
| Whole path segments | Phase 2 |
| Tests for nearest parent, precedence, machine scoping, nested worktree | Phase 2 |
| "Git worktrees" doc updated | Phase 6 |

## Risks

| Risk | Handling |
|---|---|
| Moving exact lookup onto the shared function changes machine order | The existing header, client and local machine tests must pass unedited |
| Removing the last bundle in the edit panel now autosaves an empty binding, cutting tools mid-edit | The hint shows at once, and the 1.5 s autosave delay covers a quick swap |
| Two bind calls racing to create the same child | The unique index rejects the second, as today |

## Key files referenced

| File | Note |
|---|---|
| [`git_worktree.rs`](../../crates/mcpmux-gateway/src/services/git_worktree.rs) | Verified worktree to main checkout mapping. Reused as is |
| [`mcp_notifier.rs`](../../crates/mcpmux-gateway/src/consumers/mcp_notifier.rs) | A binding change already notifies all sessions, so children refresh |
| [`session_roots.rs`](../../crates/mcpmux-gateway/src/services/session_roots.rs) | `forget_unmapped_roots` takes a predicate, no change needed |
| [`ci.yml`](../../.github/workflows/ci.yml) | Jobs mirrored in Phase 6 |

## Related documentation

- [`cursor-workspace-bridge.md`](../manual/cursor-workspace-bridge.md)
- [`cross-machine-project-linking.md`](./cross-machine-project-linking.md)
- [`workspace-machine-binding.md`](./workspace-machine-binding.md)
- [`meta-tools-machine-scoped-binding.md`](./meta-tools-machine-scoped-binding.md)
