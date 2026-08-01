# Project Lifecycle

This is the master operational workflow for every project created from the AMPRO AI
Engineering Framework. It describes the complete life of a project — from an idea to
long-term maintenance — and it is the single reference for what happens at each stage,
who is responsible, and what must be true before the stage is finished.

It replaces scattered onboarding notes. It does not restate the rules it depends on:
the standards library in [`docs/standards/`](../standards/README.md) owns those, and
where this document and a standard differ, **the standard governs**. Setup mechanics —
prerequisites, the repository tree, the commands, and the Claude Code prompts — are
owned by [`new-project-quick-start.md`](new-project-quick-start.md) and are referenced
here rather than repeated.

Read this document for *what happens and in what order*. Read the quick start for *how
to run it*. Read the standards for *the rules*.

## 1. Lifecycle Overview

```text
Idea
  ↓
Repository Creation
  ↓
Framework Initialization
  ↓
Architecture
  ↓
Implementation
  ↓
Testing
  ↓
Documentation
  ↓
Review
  ↓
Commit
  ↓
Push
  ↓
Release
  ↓
Maintenance
```

The stages are ordered, but Implementation through Review is a loop: work cycles
through them until Review passes. Documentation is not a stage that waits until the
end — it is listed here because it is verified there, and it is written throughout.

### Idea

**Purpose.** Establish what the project is for and who it serves, before any structure
exists to constrain the answer.

**Required inputs.** The problem, the intended users, and the constraints that are
already fixed.

**Expected outputs.** A statement of purpose and scope in plain language, and a list of
the decisions the project will require.

**Documents affected.** None yet — nothing is written to a repository that does not
exist.

**Completion criteria.** The purpose can be stated in one paragraph, and the open
questions are known even if unanswered.

### Repository Creation

**Purpose.** Create the empty remote repository and the local clone that will hold the
project.

**Required inputs.** A project name in hyphenated form, and a GitHub account.

**Expected outputs.** An empty GitHub repository, cloned locally, on `main`, with
`origin` configured.

**Documents affected.** None.

**Completion criteria.** `git status` reports the branch and a clean tree; `git remote -v`
shows the intended remote. Steps are in
[`new-project-quick-start.md`](new-project-quick-start.md).

### Framework Initialization

**Purpose.** Copy the framework baseline into the new repository and make it describe
this project rather than the framework.

**Required inputs.** The framework working tree, excluding its `.git` directory.

**Expected outputs.** The full directory skeleton, the standards library unchanged, and
identity rewritten in the three files that carry it.

**Documents affected.** [`README.md`](../../README.md), [`CLAUDE.md`](../../CLAUDE.md),
[`docs/changelog/CHANGELOG.md`](../changelog/CHANGELOG.md).

**Completion criteria.** A file-by-file comparison against the framework shows only
those three files differing; every relative link resolves; every `.gitkeep` is visible
to Git; `docs/standards/` is byte-identical to the baseline.

### Architecture

**Purpose.** Establish how the system is shaped, and record the decisions that shape it.

**Required inputs.** The purpose and constraints from the Idea stage, and the user's
decisions on every open item.

**Expected outputs.** An architecture document describing what exists, and one ADR per
decision the user has made.

**Documents affected.** `docs/architecture/`, `docs/decisions/`.

**Completion criteria.** Every architectural choice traces to a user decision or is
marked as an open assumption pending confirmation. No ADR records anything the user has
not decided. Governed by
[`architecture-decisions.md`](../standards/architecture/architecture-decisions.md),
[`adr-format.md`](../standards/architecture/adr-format.md), and
[`architecture-documentation.md`](../standards/architecture/architecture-documentation.md).

### Implementation

**Purpose.** Build the decided design.

**Required inputs.** The architecture document, the relevant ADRs, and the existing code.

**Expected outputs.** Working code in the directory that owns its kind — `apps/`,
`services/`, `packages/`, `scripts/`, `prompts/`, or `templates/`.

**Documents affected.** `docs/architecture/` where components, boundaries, or data flow
changed; `docs/api/` where a published interface changed.

**Completion criteria.** The change is complete, files are placed per
[`repository-structure.md`](../standards/project/repository-structure.md), and the
security baseline in [`secure-coding.md`](../standards/security/secure-coding.md) holds.

### Testing

**Purpose.** Establish that the code does what it is supposed to do, not what it happens
to do.

**Required inputs.** The requirement the change implements, and the project's existing
test command.

**Expected outputs.** Tests covering public behavior, boundaries, error paths, and a
regression test for every fixed bug.

**Documents affected.** `README.md` or `docs/developer/`, where the command that runs
the suite is recorded.

**Completion criteria.** The full suite ran and its results were reported, including
pre-existing failures. Where a project has no test infrastructure, that absence is
stated and the choice of framework is brought to the user — it is never chosen for them.
Governed by [`testing-standards.md`](../standards/testing/testing-standards.md).

### Documentation

**Purpose.** Ensure the repository describes the project as it now exists.

**Required inputs.** The change that was made, and the set of documents that describe
what it touched.

**Expected outputs.** Every affected document updated, in the same piece of work.

**Documents affected.** Determined by the matrix in section 3.

**Completion criteria.** Nothing in the repository describes a state that no longer
exists, every index lists what its directory now contains, and every link resolves.
Governed by
[`documentation-lifecycle.md`](../standards/documentation/documentation-lifecycle.md).

### Review

**Purpose.** Examine what actually changed, before it becomes a permanent record.

**Required inputs.** `git status` and the full `git diff`.

**Expected outputs.** A confirmed diff with no unintended files, no secrets, no
machine-specific absolute paths, and no missing documentation.

**Documents affected.** None — review reads, it does not write.

**Completion criteria.** Every changed line is accounted for and intended.

### Commit

**Purpose.** Record one logical change, completely, with a message that explains it.

**Required inputs.** Explicit authorization to commit, and a reviewed diff.

**Expected outputs.** One commit on a branch, containing exactly the intended files.

**Documents affected.** None beyond those already updated — documentation ships in the
same commit as the change.

**Completion criteria.** Files were staged by name; the subject is imperative and under
72 characters; the message claims nothing unverified; `git status` was shown. Governed
by [`commit-standards.md`](../standards/git/commit-standards.md) and
[`git-workflow.md`](../standards/git/git-workflow.md).

### Push

**Purpose.** Publish the commit to the remote.

**Required inputs.** Explicit authorization to push — **separate** from the
authorization to commit.

**Expected outputs.** The branch on the remote, with local and remote pointing at the
same commit.

**Documents affected.** None.

**Completion criteria.** `git status`, `git branch -vv`, and `git ls-remote --heads origin`
agree, and the local and remote SHAs are identical. Pushing is outward-facing and treated
as irreversible under
[`change-authorisation.md`](../standards/project/change-authorisation.md) Rule 6.

### Release

**Purpose.** Mark a set of changes as a version and state what changed for its users.

**Required inputs.** The user's decision on the version number, and the accumulated
`[Unreleased]` changelog entries.

**Expected outputs.** A dated version section in
[`docs/changelog/CHANGELOG.md`](../changelog/CHANGELOG.md), and a tag if one was
explicitly requested.

**Documents affected.** `docs/changelog/CHANGELOG.md`; `README.md` and `docs/setup/` if
installation or usage changed.

**Completion criteria.** The release checklist in section 10 is complete. Note that this
framework defines no release automation, no version scheme, and no tagging convention —
those are the project's to decide and record.

### Maintenance

**Purpose.** Keep the project true over time: fix defects, absorb changes, and prevent
documentation from drifting away from reality.

**Required inputs.** Reported problems, dependency changes, and the project's current
documentation.

**Expected outputs.** Fixes with regression tests, updated documentation, and new ADRs
where decisions were revisited.

**Documents affected.** Any — determined by the matrix in section 3.

**Completion criteria.** The health checklist in section 8 passes. A reversed decision is
a **new** ADR superseding the old one; the old record stays in place, marked.

## 2. Workflow Responsibilities

"Responsible" names who owns the outcome of the stage. The remaining columns state what
each participant does in it.

| Stage | Responsible | Claude | Developer | Git | GitHub | Documentation |
|---|---|---|---|---|---|---|
| Idea | Developer | Asks clarifying questions; records nothing | Defines purpose, users, constraints | — | — | None yet |
| Repository Creation | Developer | May report state; does not create remotes | Creates the remote, clones it | `git clone`, `git status` | Empty repository created | None |
| Framework Initialization | Developer | Copies baseline and rewrites identity, on request | Approves the plan and the identity text | Untracked tree | — | `README.md`, `CLAUDE.md`, `CHANGELOG.md` |
| Architecture | Developer | Enumerates decisions, presents options, recommends | **Decides** | — | — | `docs/architecture/`, `docs/decisions/` |
| Implementation | Developer | Writes code within the decided design | Directs scope, reviews | Working tree changes | — | `docs/architecture/`, `docs/api/` |
| Testing | Developer | Writes tests from requirements; runs the suite | Chooses the framework if none exists | — | — | `README.md` or `docs/developer/` |
| Documentation | Claude | Updates every affected document | Confirms accuracy | — | — | Per section 3 |
| Review | Developer | Presents `git status` and full `git diff` | **Reviews and approves** | `git diff` | — | Confirms updates present |
| Commit | Developer | Stages by name and commits **only when told** | **Authorizes** | `git add`, `git commit` | — | Ships in the same commit |
| Push | Developer | Pushes **only when told separately** | **Authorizes separately** | `git push` | Branch appears | — |
| Release | Developer | Prepares changelog section; tags only on request | **Decides the version** | `git tag` on request | Release visible | `CHANGELOG.md` |
| Maintenance | Developer | Reports problems; fixes what is asked | Prioritizes and decides | Ongoing | Ongoing | Any affected document |

Two columns never move: **decisions belong to the developer**, and **Git state changes
only on explicit request**. Claude analyzes, recommends, and executes within an
authorization; it does not decide and it does not publish.

## 3. Documentation Update Matrix

This matrix is keyed by **what changed**. The complementary view — keyed by
**documentation location** — is in
[`new-project-quick-start.md`](new-project-quick-start.md#documentation-update-matrix),
and the rule both express is owned by
[`documentation-lifecycle.md`](../standards/documentation/documentation-lifecycle.md)
Rule 2.

| If you changed… | Files that MUST be updated |
|---|---|
| Architecture — components, boundaries, data flow | `docs/architecture/`; `docs/decisions/` if a decision was made; `README.md` if the structure changed |
| Business logic — observable behavior | `docs/changelog/CHANGELOG.md`; `docs/user/` if a workflow changed; tests covering the new behavior |
| API — a published interface | `docs/api/`; `docs/changelog/CHANGELOG.md`; marked as breaking if it is |
| Prompt — a template or system prompt in `prompts/` | `docs/architecture/` if it changes system behavior; `docs/changelog/CHANGELOG.md` if users see the difference |
| Agent — an agent's instructions or capabilities | `docs/architecture/`; `docs/decisions/` if the capability was a decision; `docs/changelog/CHANGELOG.md` |
| Workflow — how work is carried out in the project | `docs/developer/`; `CLAUDE.md` if it changes what the assistant does; `docs/standards/` only if a rule itself changed |
| Git process — branching, commits, releases | `docs/standards/git/`; `CLAUDE.md` if its summary is affected; `README.md` if contributors follow it |
| Database — schema, storage model, migrations | `docs/architecture/`; `docs/decisions/` for the storage decision; `docs/setup/` if setup steps changed; migration scripts in `scripts/` |
| UI — screens, flows, or user-facing behavior | `docs/user/`; `docs/changelog/CHANGELOG.md`; `docs/architecture/` if components changed |
| Testing — framework, layout, or the command | `README.md` or `docs/developer/` for the command; `docs/decisions/` if the framework was chosen |
| Deployment — hosting, environments, pipelines | `docs/developer/`; `docs/decisions/` for the target; `docs/setup/` if configuration changed |
| Security — authentication, authorization, crypto, validation | `docs/architecture/`; `docs/decisions/` for the approach; `docs/changelog/CHANGELOG.md` under `Security`; called out explicitly in the report |
| Configuration — options the project reads | `docs/setup/`; `.env.example` if it is secret-bearing; `docs/developer/` if it affects operation |
| Environment variables | `.env.example` — names and obvious placeholders only; `docs/setup/`; never the real values, anywhere tracked |
| Release — a version is cut | `docs/changelog/CHANGELOG.md` — `[Unreleased]` becomes a dated version section |
| Breaking change | `docs/changelog/CHANGELOG.md`, marked explicitly with what the reader must do; `docs/api/`; `docs/user/` |
| Bug fix — user-visible | `docs/changelog/CHANGELOG.md` under `Fixed`; a regression test that failed before the fix |
| New feature | `docs/changelog/CHANGELOG.md` under `Added`; `docs/user/`; `docs/api/` if it exposes an interface; tests |

Internal refactoring with no observable effect gets no changelog entry — the changelog
records user-visible change, and internal churn is noise to the people reading it.

Where a document is superseded, it moves to `docs/archive/` with a note on what replaced
it. It is never deleted silently, and deletion requires explicit approval.

## 4. Standard Daily Workflow

The commands for each step are in
[`new-project-quick-start.md`](new-project-quick-start.md#exact-powershell-commands).

**Morning**

1. **Open the repository** in VS Code, at the project root.
2. **Pull the latest.** `git pull` — establish what changed while you were away.
3. **Run status.** `git status` and `git branch -vv`. Know the branch and the tree state
   before touching anything.
4. **Review open work.** Read `docs/changelog/CHANGELOG.md` under `[Unreleased]`, and any
   ADR or architecture document marked open or planned.

**Development**

5. **Start Claude** from the project root, with the working directory confirmed.
6. **Inspect** before editing — have Claude read the files it will change and report,
   rather than acting on an assumption about them.
7. **Develop** within an explicitly stated scope.
8. **Validate.** Run the project's own checks. Where the project defines none, say so
   rather than passing over it in silence.
9. **Update documentation** per section 3, as part of the change and not after it.

**Close**

10. **Review `git diff`** in full. An unreviewed diff is an unreviewed change.
11. **Commit** only after authorizing it explicitly, on a branch.
12. **Push** only after authorizing it separately.
13. **Verify GitHub** — compare local and remote SHAs and confirm the branch is present.

## 5. Decision Points

### When an ADR Is Required

An ADR is written when the **user has made** a significant technical decision — a
language, framework, runtime, or library; a database or storage model; a hosting target
or deployment model; an authentication or authorization approach; a third-party service
or integration; a protocol, message format, or interface boundary; a testing framework
or tooling choice.

It is written **after** the decision, never before. An ADR proposing something the user
has not agreed to is not an ADR; it is a proposal, and proposals live in
`docs/architecture/` labeled as proposals, never occupying an ADR number.

A reversed decision is a **new** ADR that supersedes the old one, linked in both
directions. The superseded record stays in place, marked. Records are immutable except
for their status. See
[`architecture-decisions.md`](../standards/architecture/architecture-decisions.md) and
[`adr-format.md`](../standards/architecture/adr-format.md).

### When CHANGELOG Must Change

When anything changes what a user of the project experiences: a new capability, altered
behavior, a fixed defect, a removed feature, a changed interface, or a security issue
addressed. "User" includes developers consuming a library or API.

It does **not** change for refactoring, internal renaming, test additions, formatting, or
dependency updates with no observable effect.

Entries are written in the same work as the change, under `[Unreleased]`, in one sentence,
from the reader's point of view. Released sections are never rewritten — a mistake in a
released entry is corrected by a note in the current unreleased section. See
[`changelog-standards.md`](../standards/documentation/changelog-standards.md).

### When README Changes

When the project's purpose, structure, or setup changes. It is the entry point and the
first document to go stale. Any change to what the project is, how it is laid out, or how
it is set up reaches it in the same piece of work — including adding a document that
readers need to be able to find.

### When CLAUDE.md Changes

When the working rules or conventions for the repository change — not when the project's
code changes. `CLAUDE.md` summarizes the standards library and states the precedence
order. If a change to it would contradict a standard, the standard is what needs
discussing, not the summary.

### When Standards NEVER Change

`docs/standards/` does not change as a side effect of anything. It is not touched while
initializing a project, rewriting identity, implementing a feature, fixing a bug,
preparing a release, or making a document consistent with itself.

A standard changes only when **the rule itself** is being changed — deliberately, as its
own piece of work, with explicit authorization, and with the reason recorded.

Where a standard appears to contradict another standard, that is a defect in the library.
It is **reported to the user, not resolved at runtime**, in either direction. Where a
standard contradicts `CLAUDE.md`, the standard governs and no change is required. Where a
document outside the library contradicts a standard, the document is wrong.

## 6. Git Workflow Summary

Every rule here is owned by
[`git-workflow.md`](../standards/git/git-workflow.md),
[`commit-standards.md`](../standards/git/commit-standards.md), and
[`pull-request-standards.md`](../standards/git/pull-request-standards.md).

**Repository initialization.** Git is initialized only on request, or when creating a new
project from the framework, with `main` as the initial branch. The working directory is
confirmed first — initializing inside a parent directory or another repository is tedious
to unpick.

**Branch strategy.** Work is not committed directly to `main`. Where a commit is requested
and the repository is on `main`, a branch is created first and the fact is stated. Branch
names are kebab-case and named for the work they carry; an existing convention in the
repository takes precedence over any default.

**Commit rules.** One logical change per commit, complete. Files staged by name — blanket
staging sweeps in editor state, build output, and local configuration. Subject line
imperative, specific, under 72 characters, capitalized, no trailing period. A body
explaining *why* where the reason is not self-evident. Nothing secret, generated, or
incidental. The message claims nothing that was not verified, and carries the project's
attribution trailer.

**Push rules.** Pushing is a separate authorization from committing, every time.
Committing is never authorization to push. Pushing is outward-facing and treated as
irreversible: once content has left, it cannot be recalled. Force-pushing and any form of
history rewriting require explicit approval naming that operation, and are refused rather
than casually approved on a branch that has already been pushed.

**Release tagging.** Tags are created only on explicit request. This framework defines no
version scheme and no tagging convention — the version is the user's decision, and the
convention, once chosen, is recorded in `docs/developer/` and followed thereafter.

**Verification.** Every operation that changes repository state ends with `git status`,
shown. After a push, local and remote are compared directly: `git branch -vv`,
`git ls-remote --heads origin`, and matching SHAs from `git rev-parse`.

**Recovery.** Uncommitted work is never discarded. `git reset --hard`, `git checkout --`,
`git restore`, `git clean`, and stash drops destroy work that exists nowhere else, and
none is run without explicit approval naming that operation — with what would be lost
reported first. A mistake in a **published** commit is corrected by a new commit, never by
amending or rebasing. A mistake in an unpublished commit may be amended, with approval.

## 7. Claude Workflow

Each stage states exactly what Claude may do. **Read** covers inspecting files.
**Modify** covers creating and editing them. **Stage**, **Commit**, and **Push** are three
separate Git authorizations, and none implies another. Copy-paste prompts for these
stages are in
[`new-project-quick-start.md`](new-project-quick-start.md#claude-code-prompts).

| Stage | Read | Modify | Stage | Commit | Push |
|---|---|---|---|---|---|
| Initial inspection | Yes | No | No | No | No |
| Planning | Yes | No | No | No | No |
| Implementation | Yes | Yes — within the stated scope | No | No | No |
| Validation | Yes | No | No | No | No |
| Documentation | Yes | Yes — the documents the change affects | No | No | No |
| Commit authorization | Yes | No | Yes — named files only | Yes | No |
| Push authorization | Yes | No | No | No | Yes |
| Completion report | Yes | No | No | No | No |

**Initial inspection.** Establish the repository's actual state: files, structure, `git
status`, branch, remotes, history, and the standards that govern the task. Report, and
stop. Prior context is not evidence — the repository is.

**Planning.** Produce the plan and list every file that will be created or modified, with
the reason for each. Surface any decision that belongs to the user, and any ambiguity
where two readings lead to materially different work. Wait for approval.

**Implementation.** Make the approved change, within the stated scope. Problems found
outside that scope are reported, not fixed — an unrequested fix arrives mixed into
requested work, where it is hardest to review.

**Validation.** Confirm files exist on disk and hold what they should. Run the project's
own checks; where none exist, say so. Failures are reported with their output, in the same
response, not summarized into vagueness.

**Documentation.** Update every document the change affects, per section 3, in the same
piece of work. Update any index whose directory gained content.

**Commit authorization.** Only on an explicit request to commit. Create a branch if on
`main`, stage the named files, show what is staged, commit, then show `git status`. Never
push as part of this.

**Push authorization.** Only on an explicit request to push, separate from the commit.
Never force-push. Never rewrite history. Verify local against remote afterward.

**Completion report.** State exact repository-relative paths, the commands run, what was
verified and how, what failed, what was skipped, and what remains open. Completion is
claimed against the request, not against a passing check.

## 8. Project Health Checklist

Run periodically, and before any release.

- [ ] **Architecture** — `docs/architecture/` describes the system as it exists; planned and proposed material is labeled as such
- [ ] **Documentation** — no document describes a state that no longer exists; every index lists its directory's contents
- [ ] **Tests** — the suite runs from one documented command and passes; every fixed bug has a regression test; absence of test infrastructure is stated, not hidden
- [ ] **Git** — no uncommitted work sitting unexplained; branch tracking correct; history not rewritten
- [ ] **Repository** — files live in the directory that owns their kind; no scratch files at the root; every empty directory carries `.gitkeep`
- [ ] **Automation** — scripts in `scripts/` still run, and their documented steps still match what they do
- [ ] **Standards** — `docs/standards/` unchanged unless a rule was deliberately changed; no contradiction left unreported
- [ ] **Links** — every relative link in every Markdown file resolves
- [ ] **Changelog** — `[Unreleased]` reflects every user-visible change since the last release; released sections untouched
- [ ] **README** — purpose, structure, and setup are current; new documents are discoverable from it
- [ ] **Security** — no secret in any tracked file or commit message; `.env` gitignored; `.env.example` holds names and obvious placeholders only; no machine-specific absolute path in tracked documentation

## 9. End-of-Day Checklist

- [ ] `git status` reviewed — nothing unexpectedly modified or untracked
- [ ] Work either committed with authorization, or deliberately left uncommitted and known to be so
- [ ] No uncommitted work that would be painful to lose sitting unbacked
- [ ] Documentation for today's changes written today, not deferred
- [ ] `[Unreleased]` changelog entries added for anything user-visible
- [ ] Every relative link added today resolves
- [ ] No secret written into any tracked file
- [ ] Anything explained in conversation but not yet written down is now in the repository
- [ ] Open questions and blocked items recorded where the next session will find them
- [ ] Branch state and next step noted, so tomorrow starts from the repository rather than memory

## 10. Release Checklist

- [ ] The version number is the **user's** decision, and is recorded
- [ ] Every change in the release is committed and pushed
- [ ] `[Unreleased]` moved into a dated version section, newest first
- [ ] Entries grouped under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, omitting empty headings
- [ ] Every entry reads from the outside, in one sentence, without internal names or paths
- [ ] Breaking changes marked explicitly, stating what the reader must do
- [ ] No released section from a previous version was edited
- [ ] The full test suite ran and its results are reported, including pre-existing failures
- [ ] `README.md` and `docs/setup/` current for installation and usage
- [ ] `docs/api/` current for every published interface
- [ ] Architecture documentation matches what is being shipped
- [ ] No secret in any tracked file or commit message in the release
- [ ] Every relative link resolves
- [ ] Tag created only if explicitly requested, following the project's recorded convention
- [ ] Local and remote agree — SHAs compared, branch confirmed on the remote

## 11. Common Failure Modes

Prevention is covered in
[`new-project-quick-start.md`](new-project-quick-start.md#common-mistakes). This section
covers **detection and recovery**.

**Repository corruption.** *Detect:* Git reports a broken index, missing objects, or a
detached state nobody created. *Recover:* do not run destructive repair commands. Report
the exact error. A clean clone from the remote is usually the safe path, with local
changes copied out first — but discarding local work requires explicit approval naming the
operation.

**Wrong working directory.** *Detect:* Claude reports files that do not belong to this
project, or `git status` shows changes in an unexpected repository. *Recover:* stop
immediately, confirm the working directory, and check whether files were written outside
the project. Files written elsewhere are found before anything else proceeds.

**Forgotten documentation.** *Detect:* the health checklist in section 8, or a document
describing behavior that no longer exists. *Recover:* update it in the next piece of work
and record why it drifted. Documentation deferred once tends to be deferred again.

**Broken links.** *Detect:* the link validation described in
[`new-project-quick-start.md`](new-project-quick-start.md#8-validate-files-and-relative-links).
*Recover:* fix the path, or point at the containing directory where the target does not
exist yet. A link to a file that does not exist is a defect regardless of intent.

**Skipped changelog.** *Detect:* a user-visible change with no `[Unreleased]` entry.
*Recover:* add the entry now. Never rewrite a released section to insert it — corrections
go in the current unreleased section.

**Framework identity remaining.** *Detect:* `README.md` or `CLAUDE.md` still describing
the framework rather than this project. *Recover:* rewrite identity only — the name,
description, and purpose. Leave every rule intact.

**Secrets committed.** *Detect:* a credential in a tracked file or a commit message.
*Recover:* stop and report the file, the line, and the kind of credential — **never the
value**. Do not remove it, rotate it, or rewrite history unilaterally. A committed secret
is compromised regardless of whether the repository is private, and rotation is the only
reliable remedy. Whether to rotate is the user's decision.

**Missing ADR.** *Detect:* an architectural choice in the code or documents that traces to
no recorded decision. *Recover:* do not write the ADR retroactively as if the decision had
been made. Surface the choice, confirm what the user actually decided and when, then record
it. An invented decision is indistinguishable from a real one once written.

**Improper push.** *Detect:* content on the remote that was not authorized, or a force-push
that rewrote shared history. *Recover:* report exactly what left the repository and when.
Treat it as irreversible — it has been seen, cached, or cloned. Any correction is a new
commit, and any history repair is the user's decision.

## 12. Golden Rules

1. **The repository is the source of truth.** Not chat history, not memory, not a previous
   session's report. Read it.
2. **Inspect before acting.** Never write to a path without first establishing what is
   there.
3. **Existing work is preserved by default.** Overwriting, deleting, renaming, and moving
   require explicit approval, per action.
4. **Decisions belong to the user.** The assistant analyzes, surfaces trade-offs, and
   recommends. It does not decide.
5. **Scope is the deliverable.** Not narrowed, not widened. Improvements outside the
   request are proposed, not performed.
6. **Claims require evidence.** No statement of success without something that establishes
   it. Verified, unverified, and skipped are distinct.
7. **Modify, commit, and push are three separate authorizations.** None implies the next.
8. **Documentation ships with the change.** Deferred documentation is documentation that
   does not get written.
9. **Knowledge belongs in the repository.** If it was explained in conversation and matters
   later, write it down.
10. **Standards change only deliberately.** Never as a side effect. A contradiction between
    standards is reported, not resolved at runtime.
11. **Secrets never enter tracked files.** Names and obvious placeholders only. Exposure is
    reported by location and kind, never by value.
12. **An ADR records a decision already made.** Anything else is a proposal, and belongs
    elsewhere.
13. **Paths in documentation are repository-relative.** Absolute paths from one machine are
    wrong everywhere else.
14. **Every empty directory carries `.gitkeep`.** Git tracks files, not directories.
15. **Report honestly.** Failures with their output, skips named, exact paths given. A
    report of success that was not verified is a defect in the work.
