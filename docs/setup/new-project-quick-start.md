# New Project Quick Start

This guide takes you from an empty GitHub repository to a working project built on the
AMPRO AI Engineering Framework, using VS Code, PowerShell, and Claude Code.

It is written for someone opening VS Code and Claude Code for the first time. Every
command is copy-paste ready. Paths are given as placeholders you substitute, never as
paths from any particular machine.

The rules this guide applies are not invented here. They come from the standards
library in [`docs/standards/`](../standards/README.md), which is authoritative for
repository behavior. Where this guide summarizes a standard, the standard governs.

## Prerequisites

Install and confirm each of the following before starting.

| Requirement | Why it is needed | Confirm with |
|---|---|---|
| Git | Version control, cloning, committing, pushing. | `git --version` |
| GitHub account and repository | The remote the project is pushed to. | Sign in at github.com |
| VS Code | The editor, and the terminal Claude Code runs in. | `code --version` |
| Claude Code | The AI assistant that performs work in the repository. | `claude --version` |
| PowerShell | The shell every command in this guide assumes. | `$PSVersionTable.PSVersion` |

Run the version checks together:

```powershell
git --version
code --version
claude --version
$PSVersionTable.PSVersion
```

Set your Git identity if you have not already. Git records it in every commit:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Set `main` as the default branch for new repositories, so `git init` does not produce
`master`:

```powershell
git config --global init.defaultBranch main
```

## Where the Framework Is Located

The framework is a repository like any other. It has no fixed home on disk, and nothing
in it depends on where it sits. Three placeholders appear throughout this guide:

| Placeholder | Meaning |
|---|---|
| `<path-to-framework>` | The directory holding your clone of the framework repository. |
| `<path-to-new-project>` | The directory holding the new project you are creating. |
| `<github-repository-url>` | The HTTPS or SSH clone URL of the new project's GitHub repository. |

Substitute your own values. Do not copy a path from any example into a tracked file.

Inside the repository, every path is written relative to the repository root —
`docs/standards/`, not an absolute path. This is required by
[`documentation-standards.md`](../standards/documentation/documentation-standards.md)
Rule 6: absolute paths do not survive being cloned, moved, or read by anyone else.

The two files at the root define how the repository works:

| File | Role |
|---|---|
| [`README.md`](../../README.md) | The entry point. What the project is, its structure, and where the rest of the documentation lives. |
| [`CLAUDE.md`](../../CLAUDE.md) | Instructions for Claude Code. Delegates repository behavior to the standards library and states the precedence order. |

## Complete Repository Tree

```text
<path-to-new-project>/
├── README.md                 Entry point: what the project is and how to use it
├── CLAUDE.md                 Instructions and precedence rules for Claude Code
├── apps/                     Deployable applications and user-facing entry points
├── services/                 Long-running backend services, APIs, and workers
├── packages/                 Shared internal libraries imported by apps and services
├── scripts/                  Build, deployment, migration, setup, maintenance scripts
├── prompts/                  Prompt templates and agent instructions, versioned
├── templates/                Reusable file and code templates used within the project
├── assets/                   Static non-code resources: images, fonts, sample data
│   └── repo-template/        Boilerplate files used when scaffolding repositories
├── tests/                    Cross-cutting integration, end-to-end, and system tests
└── docs/
    ├── standards/            The rules governing how work is performed
    │   ├── README.md         Index of the standards library
    │   ├── project/          Working agreement, authorization, verification, structure
    │   ├── architecture/     Architecture decisions, ADR format, architecture docs
    │   ├── documentation/    Documentation standards, lifecycle, changelog standards
    │   ├── git/              Git workflow, commit standards, pull request standards
    │   ├── security/         Secrets management, secure coding
    │   └── testing/          Testing standards
    ├── architecture/         System design: components, boundaries, data flow
    ├── decisions/            Architecture Decision Records (ADRs)
    ├── api/                  Published interface documentation: endpoints, schemas
    ├── setup/                Installation, environment, and configuration steps
    ├── developer/            Building, operating, deploying, troubleshooting
    ├── user/                 End-user guides, tutorials, and manuals
    ├── changelog/
    │   └── CHANGELOG.md      User-visible and release-relevant changes
    ├── references/           External specifications, vendor docs, research
    └── archive/              Superseded documentation, retained for traceability
```

### What Belongs Where

The distinctions that are easiest to get wrong:

| Directory | Holds | Does not hold |
|---|---|---|
| `apps/` | Applications a person runs or opens. Each is independently runnable. | Backend services with no user interface — those are `services/`. |
| `services/` | Long-running services, APIs, workers. | Anything with a direct end-user interface. |
| `packages/` | Libraries imported by `apps/` and `services/`. Never deployed alone. | Deployable units. |
| `scripts/` | Operational and development tooling. | Application logic. |
| `prompts/` | Prompt templates and agent instructions as versioned artifacts. | Prompts pasted inline in source code. |
| `templates/` | Scaffolds and boilerplate used inside this project. | The framework itself. |
| `assets/` | Images, fonts, icons, sample data, design files. | Generated output. |
| `tests/` | Tests spanning more than one app, package, or service. | Unit tests, which live beside the code they cover. |

Within `docs/`, four locations are routinely confused:

| Location | Contains | The distinction |
|---|---|---|
| `docs/standards/` | Rules governing **how work is performed**. | Applies to every change, in any project. Not project-specific. |
| `docs/architecture/` | How **this system** is designed — components, boundaries, data flow. Also proposals, labeled as proposals. | Describes the current design, and may change as the design changes. |
| `docs/decisions/` | ADRs: one decision each, already made, with context, alternatives, and consequences. | A historical record. Immutable except for status. |
| `docs/setup/` | How to install, configure, and start working. | Steps a person follows, not design rationale. |

`docs/changelog/CHANGELOG.md` records what changed for a **user** of the project.
`docs/developer/` records how to build, operate, deploy, and troubleshoot it.
`docs/user/` records how to use it. `docs/api/` records published interfaces.
`docs/references/` holds external material the project depends on. `docs/archive/`
holds superseded documentation, which is moved there rather than deleted.

Every empty directory holds a `.gitkeep`. Git tracks files, not directories, so a
directory without one does not survive a clone. Its removal once the directory has real
content is permitted by
[`repository-structure.md`](../standards/project/repository-structure.md) Rule 5, but
removing it at any other time is a deletion requiring explicit approval.

## Creating a New Project

### 1. Create the GitHub Repository

Create an empty repository on GitHub. Do not add a README, `.gitignore`, or license —
the framework supplies the structure, and pre-added files produce a conflict on the
first push. Copy the clone URL; it becomes `<github-repository-url>`.

### 2. Clone the Empty Repository

```powershell
$project = "<path-to-new-project>"
git clone "<github-repository-url>" $project
cd $project
git status
```

Cloning an empty repository prints a warning that it appears to be empty. That is
expected.

### 3. Open It in VS Code

```powershell
code $project
```

Open the integrated terminal with **Ctrl+`**. Confirm the terminal's working directory
is the project root before doing anything else.

### 4. Start Claude Code

From the project root, in the integrated terminal:

```powershell
cd $project
claude
```

Claude Code operates on the directory it was started in. Starting it from the wrong
directory is the most common and most damaging mistake in this workflow.

### 5. Copy the Framework Baseline

Copy the framework's working tree into the new project. Exclude `.git` — the new
project has its own history and its own remote, and copying another repository's `.git`
directory replaces both.

```powershell
$framework = "<path-to-framework>"
$project   = "<path-to-new-project>"

Get-ChildItem -Force $framework -Exclude ".git" |
    Copy-Item -Destination $project -Recurse -Force
```

### 6. Replace Framework Identity Text

Three files carry the framework's identity and describe the new project after they are
rewritten:

| File | What changes |
|---|---|
| `README.md` | Title, purpose, and what the project is. Structure tables stay as they are. |
| `CLAUDE.md` | Only statements naming the repository. Every rule stays unchanged. |
| `docs/changelog/CHANGELOG.md` | The initial entry describes this project's baseline. |

Identity is the only thing that changes. Rewriting a rule while rewriting a name is how
a project silently stops following its own standards.

### 7. Preserve the Standards Library

`docs/standards/` is copied unchanged. Changing a standard is a deliberate act with its
own authorization — it is never a side effect of starting a project. If a standard is
genuinely wrong for this project, change it as its own piece of work, and record why.

### 8. Validate Files and Relative Links

Confirm the copy is faithful, then confirm every relative link resolves:

```powershell
Compare-Object `
    (Get-ChildItem $framework -Recurse -Force | Where-Object { $_ -notlike "*\.git\*" } | ForEach-Object { $_.FullName.Substring($framework.Length) }) `
    (Get-ChildItem $project   -Recurse -Force | Where-Object { $_ -notlike "*\.git\*" } | ForEach-Object { $_.FullName.Substring($project.Length) }) `
    -IncludeEqual |
    Sort-Object InputObject |
    Format-Table SideIndicator, InputObject -AutoSize
```

Every row shows `==`. A `<=` means a file is missing from the new project; a `=>` means
something extra is present.

```powershell
$broken = @()
Get-ChildItem -Recurse -Force $project -Filter *.md |
    Where-Object { $_.FullName -notlike "*\.git\*" } |
    ForEach-Object {
        $file = $_
        [regex]::Matches((Get-Content $file.FullName -Raw), '\]\(([^)]+)\)') | ForEach-Object {
            $link = $_.Groups[1].Value
            if ($link -notmatch '^(https?:|mailto:|#)') {
                $target = ($link -split '#')[0]
                if ($target -and -not (Test-Path (Join-Path $file.DirectoryName $target))) {
                    $broken += "$($file.Name) -> $link"
                }
            }
        }
    }
"Broken links: $($broken.Count)"
$broken
```

`Broken links: 0` is the only acceptable result.

Then confirm Git can see every directory:

```powershell
git status --porcelain -uall
```

Each `.gitkeep` appears as untracked. A directory producing no entry is invisible to
Git and will not survive a clone.

## Exact PowerShell Commands

Set the variables once per session; every command below reuses them.

```powershell
$framework = "<path-to-framework>"
$project   = "<path-to-new-project>"
$repoUrl   = "<github-repository-url>"
```

**Clone and enter the repository:**

```powershell
git clone $repoUrl $project
cd $project
git status
```

**Start Claude Code in the correct directory:**

```powershell
cd $project
claude
```

**Verify the repository before committing:**

```powershell
git status
git status --porcelain -uall
git diff
git diff --stat
```

**Stage:**

```powershell
git add <path> <path>
git status
git diff --cached --stat
```

Files are staged by name.
[`commit-standards.md`](../standards/git/commit-standards.md) Rule 4 excludes blanket
staging, because `git add .` and `git add -A` sweep in editor state, build output, and
local configuration nobody intended to commit. Review what is staged before committing.

**Create a branch, then commit:**

```powershell
git checkout -b <branch-name>
git commit -m "<imperative subject under 72 characters>"
git status
```

[`git-workflow.md`](../standards/git/git-workflow.md) Rule 3 requires a branch rather
than committing directly to `main`, unless the user asked for exactly that. Branch names
are kebab-case and named for the work they carry.

**Push:**

```powershell
git push -u origin <branch-name>
```

**Check branch tracking:**

```powershell
git branch -vv
git status
```

**Check the remote branch:**

```powershell
git ls-remote --heads origin
git rev-parse HEAD
git rev-parse origin/<branch-name>
```

The last two commands print the same SHA when the push landed correctly.

## Claude Code Prompts

Copy these verbatim. Each states what Claude may and may not do. The authority
boundaries are not stylistic — they come from
[`change-authorisation.md`](../standards/project/change-authorisation.md), under which
modifying a file, committing, and pushing are three separate authorizations, and none
implies the next.

### Initial Repository Inspection

```text
Inspect this repository and report its current state: files, directory structure,
git status, branch, remotes, and commit history. Read README.md, CLAUDE.md, and
docs/standards/README.md.

Do not create or modify any files. Do not stage, commit, or push. Report only, and
stop.
```

### Framework Migration

```text
Copy the AMPRO AI Engineering Framework baseline into this repository from
<path-to-framework>, excluding its .git directory.

Preserve exactly: file contents, directory structure, relative links, the standards
library, and CLAUDE.md behavior. Do not redesign, improve, rename, or modernize
anything.

Before writing, produce a migration plan and list every file you intend to create or
modify. Wait for my approval. After approval you may create files. Do not stage, commit,
or push. Stop after reporting.
```

### Project Identity Customization

```text
Rewrite only the repository identity in README.md, CLAUDE.md, and
docs/changelog/CHANGELOG.md so they describe this project instead of the framework.

Change only identity: the project name, description, purpose, and the initial changelog
entry. Do not change any rule, any standard, any heading that is used as a link anchor,
or any file in docs/standards/.

You may modify those three files. Do not modify any other file. Do not stage, commit, or
push. Show me every changed line and stop.
```

### Architecture Discovery

```text
Enumerate every architecture decision this project requires, following
docs/standards/architecture/architecture-decisions.md Rule 2. For each, state the
decision, whether it is Decided or Open, its source if decided, and what depends on it.

Present every Open item as a concrete choice with realistic options and trade-offs. Do
not choose for me. Do not write an ADR — ADRs record decisions I have already made.

Do not create or modify any files. Report and stop.
```

### Documentation Validation

```text
Validate the documentation in this repository: confirm every relative link resolves,
every standard in docs/standards/ carries its required sections, docs/standards/README.md
indexes every standard present, and no tracked file contains a machine-specific absolute
path.

Report findings with exact repository-relative paths. Do not fix anything you find. Do
not create or modify files. Do not stage, commit, or push. Stop after the report.
```

### Pre-Commit Review

```text
Show me git status and the full git diff of the current changes. For each changed file,
state what changed and why it was necessary.

Confirm: no secrets in any tracked file, no machine-specific absolute paths, every
relative link resolves, and the documentation required by
docs/standards/documentation/documentation-lifecycle.md Rule 2 has been updated.

Do not modify any file. Do not stage, commit, or push. Report and stop.
```

### Commit

```text
Create a branch named <branch-name>, stage the following files by name, and commit them
with this message:

<imperative subject under 72 characters>

Files to stage:
- <path>
- <path>

Before committing, show me what is staged. Do not stage anything I have not listed. Do
not push. After committing, show git status and git log --oneline -n 3, then stop.
```

### Push and Remote Verification

```text
Push the current branch to origin.

After the push, show git status, git branch -vv, and git ls-remote --heads origin, and
confirm that the remote branch points to the current commit by comparing the SHAs.

Do not modify any files. Do not force-push and do not rewrite history. Stop after the
verification report.
```

## Documentation Update Matrix

Documentation is updated in the same piece of work as the change that made it necessary,
never as a follow-up. A structural change with stale documentation is incomplete work.
This matrix restates
[`documentation-lifecycle.md`](../standards/documentation/documentation-lifecycle.md)
Rule 2, which owns it.

| Location | Update when |
|---|---|
| [`README.md`](../../README.md) | The project's purpose, structure, or setup changed. |
| [`CLAUDE.md`](../../CLAUDE.md) | The working rules or conventions for the repository changed. |
| [`docs/standards/`](../standards/README.md) | A rule governing how work is performed changed. |
| [`docs/architecture/`](../architecture/) | System design, components, boundaries, or data flow changed. |
| [`docs/decisions/`](../decisions/) | A significant technical decision was made. |
| [`docs/api/`](../api/) | A published interface changed. |
| [`docs/setup/`](../setup/) | Installation, environment, or configuration steps changed. |
| [`docs/developer/`](../developer/) | How to build, operate, deploy, or troubleshoot the project changed. |
| [`docs/user/`](../user/) | End-user behavior or workflows changed. |
| [`docs/changelog/CHANGELOG.md`](../changelog/CHANGELOG.md) | A user-visible or release-relevant change was made. |
| [`docs/references/`](../references/) | External material the project depends on was added or changed. |

Mapped from the other direction:

| Change type | Documentation required |
|---|---|
| New feature a user can see | `docs/changelog/CHANGELOG.md`; `docs/user/` if workflows changed; `docs/api/` if an interface changed |
| Bug fix a user can see | `docs/changelog/CHANGELOG.md` |
| Internal refactor with no observable effect | None — the changelog records user-visible change only |
| New or changed system component | `docs/architecture/`; `docs/decisions/` if a decision was made |
| Technology, hosting, or integration chosen | `docs/decisions/` as an ADR, after the user decides |
| New dependency or environment variable | `docs/setup/`; `.env.example` if it is configuration |
| New build, deploy, or troubleshooting procedure | `docs/developer/` |
| Directory structure changed | `README.md`; `docs/standards/project/repository-structure.md` if the baseline itself changed |
| A rule about how work is performed changed | `docs/standards/`, and `CLAUDE.md` if its summary is affected |
| A document superseded | Move to `docs/archive/` with a note on what replaced it — never delete |

Where a directory has an index listing its contents, adding to that directory includes
adding to the index.

## Standard Daily Workflow

1. **Check repository state.** Run `git status` and `git branch -vv` before anything
   else. Pull if the remote has moved ahead.
2. **Start Claude Code in the correct repository.** `cd` to the project root first, then
   run `claude`. Confirm the working directory before issuing any instruction.
3. **Inspect before editing.** Ask Claude to read the relevant files and report before
   proposing changes. The repository is the source of truth, not the previous session's
   summary.
4. **Make changes.** State the scope explicitly, and state whether Claude may modify
   files.
5. **Run verification.** Confirm files exist on disk, confirm relative links resolve, and
   run whatever checks the project defines. Where a project defines no checks, say so —
   silence is not a report.
6. **Review `git diff`.** Read the actual diff before approving anything. An unreviewed
   diff is an unreviewed change.
7. **Update documentation.** Apply the matrix above, in the same piece of work.
8. **Commit only with authorization.** Making a change is not authorization to record
   it. Say so explicitly when you want a commit.
9. **Push only with separate authorization.** Committing is not authorization to publish.
   Say so explicitly and separately.
10. **Verify GitHub after pushing.** Compare the local and remote SHAs, and confirm the
    branch appears on the remote.

## Common Mistakes

**Running Claude from the wrong directory.** Claude Code acts on the directory it was
started in. Started one level up, it can write into a parent directory or an unrelated
repository. Confirm the working directory before every session.

**Copying `.git` from another repository.** This imports another project's history,
branches, and remote — and a later push can target the wrong repository. Always exclude
`.git` when copying a baseline.

**Leaving framework identity in a project.** A README that still describes the framework
misleads every reader, and a `CLAUDE.md` naming the wrong repository misleads the
assistant. Rewrite identity in the same work as the copy.

**Using machine-specific paths in tracked documentation.** An absolute path from one
machine is wrong on every other machine. Documentation uses repository-relative paths;
guides use placeholders.

**Committing secrets.** A tracked secret is published to everyone who clones the
repository, and revocation does not remove it from history. Configuration is expressed
as names and obvious placeholders in `.env.example`; real values live in `.env`, which
is gitignored. If a secret has been committed, report the file and the kind of
credential without reproducing the value, and treat it as compromised — rotation is the
only reliable remedy, and it is the user's decision.

**Writing an ADR before the user has made the decision.** An ADR is a historical record
of a decision already made. A record of something the assistant preferred is not a
decision — it is a proposal, and proposals belong in `docs/architecture/`, labeled as
proposals, never occupying an ADR number.

**Treating commit approval as push approval.** They are separate authorizations.
Approval for one action does not extend to the next, to a different target, or to a
later occasion. Pushing is outward-facing and treated as irreversible: once content has
left, it cannot be recalled.

**Forgetting changelog or architecture updates.** Deferred documentation is documentation
that does not get written. The change is not complete until the documents it affects are
updated.

**Removing `.gitkeep` from genuinely empty directories.** The directory then vanishes
from every clone. A `.gitkeep` is removed only when its directory gains real content,
and removing it is a deletion requiring explicit approval.

## Final Checklists

### New Project Creation

- [ ] GitHub repository created empty — no README, `.gitignore`, or license added
- [ ] Repository cloned to `<path-to-new-project>` and opened in VS Code
- [ ] Claude Code started from the project root, working directory confirmed
- [ ] Framework baseline copied with `.git` excluded
- [ ] `Compare-Object` shows `==` on every row
- [ ] Identity rewritten in `README.md`, `CLAUDE.md`, and `docs/changelog/CHANGELOG.md`
- [ ] `docs/standards/` unchanged
- [ ] Relative link check reports zero broken links
- [ ] `git status --porcelain -uall` lists every `.gitkeep`

### Before Commit

- [ ] `git status` and `git diff` reviewed in full
- [ ] Every staged path staged by name and belonging to this change
- [ ] No secrets, generated output, or incidental files staged
- [ ] No machine-specific absolute path in any tracked file
- [ ] Every relative link resolves
- [ ] Documentation updated per the matrix, in this same change
- [ ] Subject line imperative, specific, under 72 characters, no trailing period
- [ ] A branch was created rather than committing directly to `main`
- [ ] The commit message claims nothing that was not verified

### Before Push

- [ ] The commit exists and `git log` shows it as expected
- [ ] Push authorized explicitly and separately from the commit
- [ ] Nothing in the commit is secret, generated, or unintended
- [ ] No history rewriting and no force-push involved

### GitHub Verification

- [ ] `git status` reports the branch up to date with its upstream
- [ ] `git branch -vv` shows the expected tracking branch
- [ ] `git ls-remote --heads origin` lists the branch
- [ ] Local `HEAD` and the remote branch SHA are identical
- [ ] The expected files are visible on GitHub

## Where to Read Further

| Question | Standard |
|---|---|
| How work is performed, universally | [`project/working-agreement.md`](../standards/project/working-agreement.md) |
| When approval is required, and what it covers | [`project/change-authorisation.md`](../standards/project/change-authorisation.md) |
| What counts as evidence | [`project/verification.md`](../standards/project/verification.md) |
| The baseline directory layout | [`project/repository-structure.md`](../standards/project/repository-structure.md) |
| What a document must look like | [`documentation/documentation-standards.md`](../standards/documentation/documentation-standards.md) |
| When documentation is written or updated | [`documentation/documentation-lifecycle.md`](../standards/documentation/documentation-lifecycle.md) |
| What belongs in the changelog | [`documentation/changelog-standards.md`](../standards/documentation/changelog-standards.md) |
| Which Git operations require a request | [`git/git-workflow.md`](../standards/git/git-workflow.md) |
| What a commit contains and says | [`git/commit-standards.md`](../standards/git/commit-standards.md) |
| When a pull request may be opened | [`git/pull-request-standards.md`](../standards/git/pull-request-standards.md) |
| Credentials and secret material | [`security/secrets-management.md`](../standards/security/secrets-management.md) |
| The security baseline for code | [`security/secure-coding.md`](../standards/security/secure-coding.md) |
| Test design | [`testing/testing-standards.md`](../standards/testing/testing-standards.md) |
| Who owns architecture decisions | [`architecture/architecture-decisions.md`](../standards/architecture/architecture-decisions.md) |
| What an ADR looks like | [`architecture/adr-format.md`](../standards/architecture/adr-format.md) |
| What an architecture document contains | [`architecture/architecture-documentation.md`](../standards/architecture/architecture-documentation.md) |
