# Changelog

All notable changes to this repository are recorded here, newest first.

Entries follow
[`docs/standards/documentation/changelog-standards.md`](../standards/documentation/changelog-standards.md).

## [Unreleased]

Nothing yet.

## [1.0.0] — 2026-08-01

The initial baseline of the AMPRO AI Engineering Framework, established from the master
template. The repository starts with the full directory skeleton and the complete
standards library rather than an empty tree.

### Added

- **Directory skeleton** — the baseline layout defined by
  [`docs/standards/project/repository-structure.md`](../standards/project/repository-structure.md),
  with `.gitkeep` markers preserving every otherwise-empty directory.
- **Standards library** at `docs/standards/` — sixteen standards across six domains,
  indexed in [`docs/standards/README.md`](../standards/README.md). Every standard uses
  the same structure: Status, Applies to, Purpose, Rules, Required Workflow, and
  Compliance Checklist.
- **Foundation** — `project/working-agreement.md` as the root standard, with
  `project/change-authorisation.md`, `project/verification.md`, and
  `project/repository-structure.md`.
- **Architecture** — `architecture/architecture-decisions.md`,
  `architecture/adr-format.md`, and `architecture/architecture-documentation.md`.
- **Documentation** — `documentation/documentation-standards.md`,
  `documentation/documentation-lifecycle.md`, and
  `documentation/changelog-standards.md`.
- **Git** — `git/git-workflow.md`, `git/commit-standards.md`, and
  `git/pull-request-standards.md`.
- **Security** — `security/secrets-management.md` and `security/secure-coding.md`.
- **Testing** — `testing/testing-standards.md`.
- **This changelog**, required by the standards library.
- **`CLAUDE.md`**, which names the standards library as authoritative for repository
  behavior, links the library index, and states the precedence order: a standard
  governs over `CLAUDE.md` where the two differ, the more specific standard governs
  within its domain, and a genuine conflict between standards is reported rather than
  resolved at runtime.
- **`README.md`**, which documents the directory structure and `docs/standards/`, and
  identifies this repository as the AMPRO AI Engineering Framework.
