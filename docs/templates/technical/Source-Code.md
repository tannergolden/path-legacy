<!--
title: '💻 SOURCE CODE'
description: 'Architecture and standards for the application source code.'
type: template
-->

<div align="center">

# 💻 SOURCE CODE

<a name="top"></a>

**The primary directory for all application logic, business rules, and architectural components.**

_Logic-first. Clean architecture. Testable by design._

</div>

---

## 🎯 Purpose & Intent

This directory houses the foundational code of the project. It is structured to separate concerns and ensure that the core logic is isolated from external frameworks or delivery mechanisms.

### Source Root

- **Location**: `[src/ | app/]`
- **Language**: `[REPLACE_ME - e.g., TypeScript 5.x]`
- **Module system**: `[ESM | CommonJS]`

### Recommended Sub-structure

- **`/app`**: Application-specific logic and entry points.
- **`/domain`**: Core business entities and logic (framework-agnostic).
- **`/infra`**: Implementation details (database, external APIs).

---

## 🗂️ The Project's Folders

The golden path ships no folder for code, so a project makes only the ones it uses, each when its first file arrives, and gives each a `README.md` that logs its files. These are the names to make them under, so every repository on the standards reads the same way:

| Folder        | Holds                                                                                                                     | Make it when                                                                                                       |
| :------------ | :------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------- |
| `src/`        | The application source, in the three layers above                                                                         | The first code is written                                                                                          |
| `tests/`      | The project's own tests: `unit/`, `integration/` and `e2e/`, one folder for each layer of the test pyramid                | The first test is written                                                                                          |
| `packages/`   | Shared libraries, one folder each, with its own manifest                                                                  | A second consumer needs shared code, as [Packages & Workspaces](Packages-&-Workspaces.md) sets out                 |
| `benchmarks/` | Pinned benchmark scripts, beside the results they produce                                                                 | A critical path has a budget to defend, as [Performance Benchmarks](benchmarks/Performance-Benchmarks.md) sets out |
| `examples/`   | Runnable examples, one file or folder per task, built by the commands the `ci` job in `.github/workflows/checks.yml` runs | The project has callers to show how to use it                                                                      |

`assets/` and `docs/` ship already, and each one's README names the folders it grows. Where the language or a tool fixes a layout of its own, such as Go's `cmd/` and `internal/` or the `app/` a framework expects, follow it, and record the choice in this document.

`.github/scripts/validate-repository.py` looks for code in `src/` and `packages/`: once either holds any, it fails until the project has a test of its own, in `tests/` or beside the code under a test name. Code kept under another name is not checked.

---

## 🧱 Layering Rules

Dependencies must point inward - the domain never imports from delivery or infrastructure:

1. **`domain` imports nothing** outside itself (and the standard library).
2. **`app` orchestrates**: it may import `domain`, and receives `infra` via injection.
3. **`infra` implements** interfaces declared by `domain`/`app`; nothing imports `infra` directly except composition roots.

> [!IMPORTANT]
> Every module must be reachable by this project's unified lint, test, and build commands - the ones CI is configured to run. Wire new tooling into those entry points rather than into bespoke scripts nobody else invokes.

---

## 📏 Quality Bar

- **Naming & style**: kebab-case files, formatter-enforced layout - see [Repository Hygiene](https://github.com/tannergolden/standards/blob/v1/docs/operations/Repository-Hygiene.md).
- **Tests live beside the layer they verify** and follow [Unit Test Standards](testing/Unit-Test-Standards.md).
- **Comments explain _why_**, decisions get an [ADR](../../adrs/README.md).

### 🔗 See also

> [!TIP]
> Every canonical guide is indexed in the [&#x1F4DA; Standards Index](https://github.com/tannergolden/standards/blob/v1/docs/README.md). If you rename or move a file, update every reference to it across the repository to prevent link drift.

---

<div align="center">

**Structured for logic. Built for scale.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by the Engineering Team. Distributed under the terms in [LICENSE](/LICENSE).

</div>
