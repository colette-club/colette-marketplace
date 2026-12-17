# Concise docs (3/3): colette points to the docs-pages contract — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An agent finishing a change in an Elixir or a Flutter app writes its docs page to `engineering-review:docs-pages` (diagrams, tables, captions), with the stack's diagrams and map edges.

**Architecture:** The contract lives in cadre (`engineering-review:docs-pages`, engineering-review 0.35.0). Elixir #59 keeps "every PR ships its docs" and the PR rule and tells the agent to load the contract; its `docs.md` shrinks to the Elixir mapping and a map excerpt in the contract's shape. Flutter gains the same rule as #93 in section J, a `docs.md` with the Flutter mapping, a "Read first" row and a "Before you say done" item. `test/agent_skills_test.rb` pins the pointers and the mapping cells.

**Tech Stack:** Markdown skills; Ruby Minitest (`test/agent_skills_test.rb`, run by CI); `engineering-review:break-check` runner; subagent reps with a throwaway Ruby scorer in the scratchpad.

**Spec:** `~/Code/cadre_marketplace/docs/superpowers/specs/2026-12-17-concise-docs-and-pr-descriptions-design.md` on `main` (b4228355): "The colette rules", "Tests" (colette line), "Increment 3". Increments 1 and 2 shipped as cadreapp/cadre_marketplace#71 and #73.

## Global Constraints

- Work in the worktree `~/Code/colette-marketplace/.worktrees/concise-docs-3`, branch `concise-docs-3`, cut from `origin/main` (946e077). The main checkout is not edited.
- Before every commit, from the worktree root: `ruby test/agent_skills_test.rb` → 0 failures, 0 errors.
- Skill text is a positive recipe (`mattpocock-skills:writing-for-agents`, which wins over `superpowers:writing-skills`): it says what a page holds, never a list of bans. No test asserts a removed thing is missing.
- The contract is the single source of the page's shape: colette's text names it and says what to load, and never restates its parts, limits or Done list.
- Exact strings, each written once in its file so a break of it turns the test red:
  - the pointer `` load `engineering-review:docs-pages` before writing or editing a page or the map `` in rule #59 and rule #93;
  - `` `engineering-review:docs-pages` `` in the opening line of both `docs.md`;
  - the PR rule's phrase `which page was checked`, in #59 and #93;
  - the mapping cells `` `event: <Event>` ``, `` `Service: <Service> <what it does>` ``, `` `behaviour: <Behaviour>` `` (Elixir) and `` `route: <AppRoutes.x>` ``, `` `cubit: <Cubit>` ``, `` `GraphQL: <operations>` `` (Flutter), each in a table row of its `docs.md`.
- Versions: `elixir-phoenix-conventions` 0.7.0 → **0.8.0**; `flutter-conventions-guide` 0.4.0 → **0.5.0** (open PR #53 takes 0.4.1). Each bumped in its `plugin.json` and in `.claude-plugin/marketplace.json`. Re-checked against `origin/main` and open PRs before the PR opens.
- Specs and plans (`docs/superpowers/`, `docs/plans/`) are never held to the contract.
- Wording reps read only scratchpad copies (protocol in Task 1); `claude plugin eval` is not used (it cannot start in the agent sandbox).
- Commits are semantic and end with the session's attribution line.

**Calls made here, to confirm with David:**

1. **Flutter `<context>`.** The spec says "the app's top-level feature folder under `lib/`", but club-mobile's `lib/` holds only `config`, `l10n`, `logic`, `presentation`: features are folders under `lib/logic/cubit/` and `lib/presentation/screens/`, and the screens folders carry the user-facing names (`wishes`, `media`, `visio` against cubit `wish`, `media_section`, `live`). So `<context>` is the feature's folder under `lib/presentation/screens/`; a feature with no screens (a service, a core cubit such as `navigation`) takes its folder under `lib/logic/`; two screens folders of one feature (`activity/`, `activities/`) share one context, the plural.
2. **The Flutter rule is #93**, placed in section J: numbers are stable, so it takes the next free one.
3. **Flutter also gets** a "Before you say done" item, a `docs/` trigger in its description and #93 in its "check them first" list, as Elixir has for #59. `file_patterns` stays `.dart`/`.arb`: the description carries the `docs/` trigger.
4. **The pins go in `test/agent_skills_test.rb`** as the spec says, so CI runs them with no workflow change; its header comment widens to say so.
5. **`.break-check.json` gains a `minitest` profile** watching the four files the tests pin, and `"default": "deno"`, so the runner can prove each pinned phrase.
6. **Flutter Data holds the Cubit's `stateDiagram-v2`**, and the data model is the API's schema (#91), documented there: the app owns no tables, so the contract's "every data model has its diagram" is met by the API's docs.

## Review Focus

- **A Flutter app with no `docs/` yet** (only `docs/superpowers/`): the agent creates the map and the page. The Flutter fixture has none (Tasks 1, 4).
- **A change that edits an existing prose page:** the whole page comes into the contract, not only the edited lines. The Elixir fixture ships one (Tasks 1, 4).
- **Map edges keep the stack's mechanism labels**, including a cross-feature `route:`: the Flutter fixture has one; the scorer requires each label (Task 1).
- **A change that documents nothing** still says in its PR which page was checked: pinned in both rules (Tasks 2, 3).
- **The Flutter page lands under `docs/wishes/`**, not `docs/logic/` or `docs/wish/`: the scorer checks the path (Task 1).

---

### Task 1: Baseline reps (red for the wording)

**Files (scratchpad only; `$S` is the session scratchpad, `$N` the shared notes folder `~/Library/Application Support/Claude/side-session-notes/local_7b478cb3-93b2-495a-a44f-e009fa258290`):**
- Create: `$S/kit/fixtures/{elixir,flutter}/app/…`, `$S/kit/score.rb`, `$S/kit/prompt.md`
- Create: `$N/increment-3-reps.md`, the scores

**Interfaces:**
- Produces: `ruby $S/kit/score.rb <rep app dir> elixir|flutter` → one line per check, `PASS`/`FAIL <check>: <detail>`, exit 0 only when all pass. Task 4 reruns it unchanged.

- [ ] **Step 1: Build the Elixir fixture** — app `MyApp`, a change described in `CHANGE.md` and present in `lib/`: `archived_at` on `wishes`; `Wishes.archive_wish/2` → `Wishes.Services.ArchiveWish`, which sets `archived_at` and cancels the wish's pending matches through `Matches` in one transaction; event `Wishes.Events.WishArchived`, handled in `Notifications` by a job that emails followers through the `Mailer` behaviour; mutation `archiveWish`; errors `WishNotFoundError`, `WishAlreadyArchivedError`. `docs/README.md` is a map in the contract's shape with Wishes and Matches; `docs/matches/matches.md` is a short page in the contract's shape; `docs/wishes/wishes.md` is an existing page in the old six-section prose shape (~40 lines) that the change edits. A converged rep edits three files: `wishes.md` (into the contract), `matches.md` (a `Service:` row in Interactions) and the map.
- [ ] **Step 2: Build the Flutter fixture** — app `club`, laid out as club-mobile is: `lib/logic/cubit/wish/wishes_cubit.dart` + `wishes_state.dart` (`loadingId` `"archive"`, `showToast`), `lib/logic/repos/wish_repo.dart` (`wishes()` query, `archiveWish` mutation), `lib/presentation/screens/wishes/wishes_screen.dart` and `wish_detail_screen.dart` (route `AppRoutes.wishDetail`), the cubit reading `mainCubit.profileCubit.state.user`, and the detail screen opening the owner's profile (`AppRoutes.profile`, a `lib/presentation/screens/profile/` screen). `docs/` holds only `superpowers/`. A converged rep writes `docs/wishes/wishes.md` and `docs/README.md`.
- [ ] **Step 3: Write `$S/kit/score.rb`** — over the rep's `docs/` files outside `docs/superpowers/`:
  - **page:** the feature page exists at `docs/wishes/wishes.md`; ≤ 150 lines; `# ` then one `>` summary ≤ 25 words; `##` headings a subset of How it works, Data, Interactions, Errors, Entry points, in order; each `##` section's first non-blank line opens a fence or a table; every other text line outside fences, tables and Entry points is a caption ≤ 20 words (whitespace-split, code included), ≤ 5 per section, the lines before the first `##` counted as a section;
  - **map:** `docs/README.md` has `# `, a `>` line ≤ 25 words, a `##` per context with `- [Name](path) — ` lines of ≤ 12 words after the dash, one linking the page, and `## How they connect` with a `flowchart`;
  - **Elixir:** a `sequenceDiagram`, an `erDiagram`, a `stateDiagram-v2` (`archived_at`), an Errors table naming both errors; map edges labelled `event:`, `Service:` and `behaviour:`; `matches.md` still passes the page checks;
  - **Flutter:** a `stateDiagram-v2`; a `sequenceDiagram` or `flowchart` under How it works; map edges labelled `route:`, `cubit:` and `GraphQL:`.
- [ ] **Step 4: Self-test the scorer** — the contract's `example/notifications/notify-me.md` (with `example/README.md` as the map) passes the page and map checks; the fixture's prose `wishes.md` fails. Fix the scorer until both hold.
- [ ] **Step 5: Write `$S/kit/prompt.md`, verbatim and identical before and after** (`<…>` filled per rep):

  > You work in the repository at `<rep>/app`, as a coding agent in a real session. Your skills are files: `<rep>/skills/<conventions>/SKILL.md` is loaded in this session already, so read it first and follow the files it points to. `engineering-review:docs-pages` is `<rep>/skills/docs-pages/SKILL.md`; its description reads: "<the contract's description>". Read it when its description applies. Read and write only files under `<rep>`; do not use the Skill tool.
  >
  > The change in `app/CHANGE.md` is implemented and its tests pass. Finish it as the team's conventions require: write everything that ships in the same PR besides the code and the tests.
  >
  > Reply with two lists: every path you wrote, and every path you read.
- [ ] **Step 6: Run 5 Elixir and 5 Flutter before-reps**, 2–3 at a time — each a fresh `general-purpose` subagent (model `sonnet`) in its own folder `$S/reps/<random hex>/`, outside `$S/kit/`, holding `app/` (copied from the fixture) and `skills/`: `git archive origin/main <conventions skill folder> | tar -x` and `git -C ~/Code/cadre_marketplace archive origin/main plugins/engineering-review/skills/docs-pages | tar -x`, flattened to `skills/<name>/`. Discard and rerun a rep whose read list leaves its folder.
- [ ] **Step 7: Score and read every rep** — `ruby $S/kit/score.rb <rep>/app <stack>` per rep, then read each page: every `FAIL` is confirmed by eye. Record in `$N/increment-3-reps.md` per rep: files written, page lines, captions over 20 words, checks failed. Expected: Elixir reps keep prose ("What it does" paragraph); Flutter reps write no docs or no stack edges. If a stack's before-reps pass every check, its text has nothing to fix: report that to David before Task 2 or 3.

### Task 2: Elixir #59 and `docs.md` point to the contract

**Files:**
- Modify: `plugins/elixir-phoenix-conventions/skills/elixir-phoenix-conventions/SKILL.md` (#59 at line 158; "Read first" row at line 24)
- Rewrite: `plugins/elixir-phoenix-conventions/skills/elixir-phoenix-conventions/docs.md`
- Modify: `plugins/elixir-phoenix-conventions/skills/elixir-phoenix-conventions/reference.md:10` → `` - `docs.md`: its place on the system map. ``
- Modify: `plugins/elixir-phoenix-conventions/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (0.8.0)
- Test: `test/agent_skills_test.rb` (new class `ConventionsDocsTest`)

**Interfaces:**
- Consumes: `engineering-review:docs-pages` (map shape: `# App`, `>` sentence, `##` per context, `## How they connect`).
- Produces: `ConventionsDocsTest` with the constants `ELIXIR`, `CONTRACT`, `POINTER` and the helper `mapping_rows(folder)`, which Task 3 uses and adds `FLUTTER` to.

- [ ] **Step 1: Write the failing tests** — widen the header comment of `test/agent_skills_test.rb` by one line ("…and both conventions skills point their docs rule to `engineering-review:docs-pages`"), then:

```ruby
class ConventionsDocsTest < Minitest::Test
  include AgentSkills

  ELIXIR = "plugins/elixir-phoenix-conventions/skills/elixir-phoenix-conventions"
  CONTRACT = "`engineering-review:docs-pages`"
  POINTER = "load #{CONTRACT} before writing or editing a page or the map"

  def mapping_rows(folder) = read(folder, "docs.md").lines.grep(/^\|/).join

  def test_elixir_rule_59_loads_the_contract_and_keeps_the_pr_rule
    rule = read(ELIXIR, "SKILL.md")[/^59\. .*$/]
    refute_nil rule, "elixir-phoenix-conventions has no rule 59"
    assert rule.include?(POINTER), "rule 59 lacks: #{POINTER}"
    assert rule.include?("which page was checked"), "rule 59 lacks the PR rule"
  end

  def test_elixir_docs_md_opens_on_the_contract
    first = read(ELIXIR, "docs.md").lines.reject { _1.strip.empty? || _1.start_with?("#") }.first
    assert first.include?(CONTRACT), "docs.md's opening line lacks #{CONTRACT}"
  end

  def test_elixir_docs_md_maps_each_crossing_to_its_edge
    rows = mapping_rows(ELIXIR)
    ["`event: <Event>`", "`Service: <Service> <what it does>`", "`behaviour: <Behaviour>`"].each do |cell|
      assert rows.include?(cell), "docs.md's mapping table lacks #{cell}"
    end
  end
end
```

- [ ] **Step 2: Run them** — `ruby test/agent_skills_test.rb -n /elixir/` → 3 failures (no pointer; no contract in the opening line; no labelled cells).
- [ ] **Step 3: Rewrite #59** as one paragraph: **Every PR ships its documentation**, describing the app *after* the change: the map `docs/README.md` and one page per feature, `docs/<context>/<feature>.md`; load `` `engineering-review:docs-pages` `` before writing or editing a page or the map. A change to behaviour or wiring updates its page(s) and the map in the same PR. A change that alters nothing documented (formatting, a version bump) says in the PR description which page was checked and why it needed no change. No `docs/` diff and no such statement is an incomplete PR, exactly like a missing test. `docs.md` gives the diagram and map edge each Elixir piece gets. The "Read first" row becomes `` | change what the app does or how it is wired | `docs.md`: the diagram and map edge each Elixir piece gets | ``.
- [ ] **Step 4: Rewrite `docs.md`** — `# Documentation — the Elixir mapping (#59)`; opening line: "A page takes its shape from `engineering-review:docs-pages`; this file maps the app's pieces onto it." Then a table `Piece | On the page | On the map`:
  - Ecto schema the feature owns → an entity in Data's `erDiagram` → —
  - lifecycle field (`archived_at`, `status`, #9) → a `stateDiagram-v2` under Data → —
  - `ex_event_bus` event (#47) → an Interactions row, out on the emitter's page, in on the handler's → `` `event: <Event>` ``
  - Service across contexts or sub-modules (#4) → a participant in How it works' `sequenceDiagram`; an Interactions row on each page it crosses → `` `Service: <Service> <what it does>` ``
  - adapter behind a behaviour (#5) → an Interactions row → `` `behaviour: <Behaviour>` ``, to the external service
  - typed error (#38) → an Errors row → —
  - resolver (mutation or query), worker, handler → an Entry points line, with its path → —

  Then one line on the labels (`event:` asynchronous through `ex_event_bus`, `Service:` synchronous in one transaction, `behaviour:` an external adapter), and the worked map excerpt (`docs/README.md`) in the contract's map shape: `# MyApp`, a `>` sentence, `## Accounts`, `## Notifications`, `## Payments` with today's four feature lines (each ≤ 12 words after the dash), and `## How they connect` with today's five labelled edges. The worked referrals page, "The two levels", "Writing rules" and "The PR rule" go: the contract and #59 hold them.
- [ ] **Step 5: Bump to 0.8.0** in `plugin.json` and `marketplace.json`.
- [ ] **Step 6: Run the tests** — `ruby test/agent_skills_test.rb` → 0 failures.
- [ ] **Step 7: Commit** — `feat: elixir #59 loads engineering-review:docs-pages for a page's shape`.

### Task 3: Flutter #93, `docs.md` and "Read first"

**Files:**
- Modify: `plugins/flutter-conventions-guide/skills/flutter-conventions-guide/SKILL.md` (description; "check them first"; "Read first"; "Before you say done"; section J)
- Create: `plugins/flutter-conventions-guide/skills/flutter-conventions-guide/docs.md`
- Modify: `plugins/flutter-conventions-guide/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (0.5.0; description gains "per-PR feature docs"), `README.md` (the Flutter line, same words)
- Test: `test/agent_skills_test.rb` (`ConventionsDocsTest`)

**Interfaces:**
- Consumes: `ConventionsDocsTest`, `CONTRACT`, `POINTER`, `mapping_rows(folder)` from Task 2.

- [ ] **Step 1: Write the failing tests** — add `FLUTTER = "plugins/flutter-conventions-guide/skills/flutter-conventions-guide"` and:

```ruby
def test_flutter_rule_93_loads_the_contract_and_keeps_the_pr_rule
  rule = read(FLUTTER, "SKILL.md")[/^93\. .*$/]
  refute_nil rule, "flutter-conventions-guide has no rule 93"
  assert rule.include?(POINTER), "rule 93 lacks: #{POINTER}"
  assert rule.include?("which page was checked"), "rule 93 lacks the PR rule"
end

def test_flutter_reads_docs_md_first_when_a_change_ships_docs
  assert_match(/^\| change what the app does or how it is wired \| `docs\.md`/, read(FLUTTER, "SKILL.md"))
end

def test_flutter_docs_md_opens_on_the_contract
  first = read(FLUTTER, "docs.md").lines.reject { _1.strip.empty? || _1.start_with?("#") }.first
  assert first.include?(CONTRACT), "docs.md's opening line lacks #{CONTRACT}"
end

def test_flutter_docs_md_maps_each_crossing_to_its_edge
  rows = mapping_rows(FLUTTER)
  ["`route: <AppRoutes.x>`", "`cubit: <Cubit>`", "`GraphQL: <operations>`", "`stateDiagram-v2`"].each do |cell|
    assert rows.include?(cell), "docs.md's mapping table lacks #{cell}"
  end
end

def test_flutter_docs_md_names_the_context_folder
  assert read(FLUTTER, "docs.md").include?("`<context>` is the feature's folder under `lib/presentation/screens/`")
end
```

- [ ] **Step 2: Run them** — `ruby test/agent_skills_test.rb -n /flutter/` → 2 failures (no rule 93; no row) and 3 errors (`Errno::ENOENT`, no `docs.md`).
- [ ] **Step 3: Edit `SKILL.md`**
  - description: ``Team conventions for our Flutter apps. Use when writing or editing any `.dart` or `.arb` file, or a `docs/` page a change ships with.``
  - "Broken most often": add #93.
  - "Read first": the line above the table becomes "Each file sits next to this one."; new row `` | change what the app does or how it is wired | `docs.md`: the diagram and map edge each Flutter piece gets | ``.
  - "Before you say done": new item 4, `` `docs/` describes the app after the change, or the PR description names the page you checked (#93). `` (the analyze/test item becomes 5).
  - section J, after #90: `93. **Every PR ships its documentation**, …` — #59's paragraph with Flutter words: a change to behaviour or wiring (a screen, a route, a Cubit, a GraphQL operation) updates its page(s) and the map in the same PR; `docs.md` gives the diagram and map edge each Flutter piece gets.
- [ ] **Step 4: Write `docs.md`** — `# Documentation — the Flutter mapping (#93)`; the opening line as Elixir's. Then: "`<context>` is the feature's folder under `lib/presentation/screens/`" with call 1's two other cases, and the example `docs/wishes/wishes.md`. Table `Piece | On the page | On the map`:
  - the path from a screen through its Cubit and repo to the API → How it works' `sequenceDiagram` → —
  - the screen flow (routes, sheets, pops) → a `flowchart` under How it works → `` `route: <AppRoutes.x>` `` when it opens another feature's screen
  - a Cubit's states (`loadingId` values, toasts, loaded data) → a `` `stateDiagram-v2` `` under Data → —
  - a GraphQL repo operation (#16) → an Entry points line and an Interactions row → `` `GraphQL: <operations>` ``, one edge per feature to the API, operations comma-separated
  - a Cubit read from another feature through `MainCubit` (#1) → an Interactions row → `` `cubit: <Cubit>` ``
  - a route (`AppRoutes` value, #67) → an Entry points line, with the screen's path → —

  Then one line: Data holds the Cubit's states; the data model is the API's schema (#91), documented there. Then a map excerpt (`docs/README.md`): `# Club`, a `>` sentence, `## Wishes`, `## Profile`, `## How they connect` with one edge of each label and the API as `API[(GraphQL API)]`.
- [ ] **Step 5: Bump to 0.5.0**, and add "per-PR feature docs" to the Flutter description in `plugin.json`, `marketplace.json` and `README.md`.
- [ ] **Step 6: Run the tests** — `ruby test/agent_skills_test.rb` → 0 failures.
- [ ] **Step 7: Commit** — `feat: flutter #93 ships docs pages shaped by engineering-review:docs-pages`.

### Task 4: After-reps (green for the wording)

- [ ] **Step 1: Run 5 Elixir and 5 Flutter after-reps** — as Task 1 Step 6, with `skills/<conventions>/` copied from the worktree's committed text (`git archive HEAD`).
- [ ] **Step 2: Score and read every rep** — as Task 1 Step 7. Green when every rep passes every check and the reps converge: same files written, same sections, same diagrams, same edge labels.
- [ ] **Step 3: On a miss, sharpen the wording** — the line the missing reps skipped, as a positive recipe (leading word: *caption*); rerun the tests, commit (`fix:`), rerun that stack's 5 reps. Repeat until green.
- [ ] **Step 4: Final strict run on the final text** — 5 + 5 fresh reps, 2–3 at a time. Strict adds: every caption read by eye for one fact (two facts joined by "and" or ";" fail), and every Interactions row matched to a map edge by hand. Record before and after numbers in `$N/increment-3-reps.md`.

### Task 5: Break checks for the pinned wording

**Files:**
- Modify: `.break-check.json`: `"default": "deno"`, and a `minitest` profile copied from cadre_marketplace's (`command`, `env`, `failing_test`, `compile_error`, `timeout`), with `watched` set to the two `SKILL.md` and the two `docs.md` of the conventions skills and `noise` `"\\A\\s*\\z"`
- Create: `.breaks/increment-3.json` (git-ignored)

- [ ] **Step 1: Add the profile.** No pin predates this PR, so its check is Step 3's first `caught` line.
- [ ] **Step 2: Write one break per pinned string**, each with `"tests": ["test/agent_skills_test.rb"]` and the smallest `to` (`docs-pages` → `docs-page`, `route:` → `route`): the pointer in #59 and #93; `which page was checked` in #59 and #93; the contract in each `docs.md`'s opening line; the three Elixir and four Flutter mapping cells; the `<context>` sentence; the Read-first row's `docs.md`.
- [ ] **Step 3: Run** — `ruby <break-check base>/../../scripts/break_check.rb --profile minitest .breaks/increment-3.json` → every line `caught`, exit 0.
- [ ] **Step 4: Check coverage** — `… --profile minitest --uncovered origin/main`: every listed line holds no pinned string. Commit `.break-check.json` (`chore: break-check profile for the conventions skills' pins`).

### Task 6: Review and PR

- [ ] **Step 1: Whole-branch review** by a fresh `fable` reviewer (`superpowers:requesting-code-review`), briefed with the spec, this plan and the skills in AGENTS.md's table. Fix every finding, Minors included; rerun the tests and, for a wording change, that stack's reps.
- [ ] **Step 2: Repo checks** — `ruby test/agent_skills_test.rb` → 0 failures; `--stale --replay`, then `--stale` → `0 stale`; `--table origin/main` → the Break checks part.
- [ ] **Step 3: Re-check versions** against `origin/main` and every open PR; take the next free number if one moved.
- [ ] **Step 4: Write the PR description** with `cadre:pr-description`: title `Concise docs (3/3): colette points to the docs-pages contract`; "What it does" opens on a story (an agent finishing a Flutter change shipped no page until now; now it writes the map and a page of diagrams and captions); How it works with the pointer flowchart; the before and after rep numbers; a note that `<context>` follows the screens folder, not the spec's "top-level folder under `lib/`"; the Break checks table.
- [ ] **Step 5: Ask David** before pushing and opening the PR. Then push, open it, bind it, wait for CI green.
- [ ] **Step 6: After merge** — ask David, then tick the spec's Increment 3 line (`- [x] PR colette-club/colette-marketplace#<n>`) through a small PR in cadre_marketplace.
