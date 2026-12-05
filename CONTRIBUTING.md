# Contributing to Boron

Thanks for your interest in improving **Boron**, a terminal-based, schema-bound JSON manager with form-driven `create` / `update` and simple, non-conditional `show` / `delete` operations. Boron is a small, dependency-free Python project, and contributions of every size are welcome: bug reports, documentation fixes, new ideas, and code.

This guide explains how to get set up, what we care about, and how to get your change merged smoothly.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Ways to Contribute](#ways-to-contribute)
- [Project Philosophy](#project-philosophy)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Coding Guidelines](#coding-guidelines)
- [Behavior You Must Preserve](#behavior-you-must-preserve)
- [Testing Your Changes](#testing-your-changes)
- [Documentation and Changelog](#documentation-and-changelog)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Review Process](#review-process)
- [Where Help Is Especially Welcome](#where-help-is-especially-welcome)
- [Security](#security)
- [License](#license)

---

## Code of Conduct

Be kind, be patient, and assume good intent. By participating in this project you agree to:

- Treat everyone with respect, regardless of experience level, background, or identity.
- Give and accept constructive feedback gracefully. Critique the code, not the person.
- Avoid harassment, personal attacks, trolling, and discriminatory language.
- Keep discussions focused and on-topic.

Maintainers may edit, close, or remove comments, issues, and pull requests that violate these expectations, and may block repeat offenders.

---

## Ways to Contribute

You do **not** need to write code to help:

| Contribution | Examples |
| --- | --- |
| **Report a bug** | Crashes, corrupted JSON output, confusing prompts, wrong behavior on a specific OS |
| **Improve documentation** | Fix typos, clarify `USERGUIDE.md`, add examples, correct outdated notes |
| **Suggest an enhancement** | Better error messages, new schema features, quality-of-life improvements |
| **Fix an issue** | Pick up an open issue and send a pull request |
| **Review** | Try out open pull requests and share feedback |
| **Test on other platforms** | Windows, macOS, and Linux behave differently around file paths |

If you're unsure whether something is worth reporting or building, open an issue and ask. A short discussion up front saves everyone time.

---

## Project Philosophy

Boron is intentionally small and opinionated. Changes are judged against these principles, so keep them in mind:

1. **No dependencies.** Boron runs on a plain Python 3 install. Please do not add third-party packages (runtime or otherwise required to run the tool). If you believe a dependency is truly justified, open an issue first.
2. **No custom query language.** Boron works directly with JSON structures using simple, non-conditional queries (dot-path `show`, ID-based `update` / `delete`). Features that turn it into a full query language (filters, joins, expressions) are out of scope unless discussed and agreed on first.
3. **Schema integrity first.** Data is created and updated through schema-driven forms so that structure stays consistent. Changes should never make it easier to silently corrupt a user's JSON file.
4. **Simple, readable, modular code.** Each command lives in its own module. Prefer clear code over clever code.
5. **Friendly in the terminal.** Prompts and messages should be clear, concise, and forgiving of mistakes.
6. **MVP mindset.** Boron is an MVP. Small, focused, well-tested improvements are preferred over large rewrites.

---

## Getting Started

### Prerequisites

- **Python 3.x** (a currently supported Python 3 release)
- **Git**
- A terminal and a text editor of your choice

There is nothing to `pip install`.

### Set up your environment

1. **Fork** the repository on GitHub.
2. **Clone** your fork:

   ```bash
   git clone https://github.com/RaktimJS/boron.git
   cd boron
   ```

3. **Add the upstream remote** so you can stay in sync:

   ```bash
   git remote add upstream https://github.com/RaktimJS/boron.git
   git fetch upstream
   ```

4. **Run Boron** to confirm everything works:

   ```bash
   python commandLine.py
   ```

   `commandLine.py` is the entry point. On some systems the interpreter is called `python3`.

---

## Project Structure

| File | Purpose |
| --- | --- |
| `commandLine.py` | Entry point. Starts Boron, handles the file prompt and the `>>>` command loop. |
| `schema.py` | Schema definition: the interactive schema builder, plus loading and maintaining schemas. |
| `create.py` | The `create` command: form-driven creation of new records. |
| `read.py` | The `show` command: dot-path queries and `show *`. |
| `update.py` | The `update` command: form-driven editing of an existing record by ID. |
| `delete.py` | The `delete` command: removing a record by ID. |
| `cache.json` | Local cache that remembers schemas for JSON files you've used before. |
| `README.md` | Project overview. |
| `USERGUIDE.md` | End-user documentation for installation, schema syntax, and commands. |
| `CHANGELOG.md` | Release history. |

When adding behavior, put it in the module that owns that command. If a helper is needed by several modules, discuss where it should live in your issue or pull request instead of duplicating it.

---

## Development Workflow

1. **Find or open an issue.** For anything beyond a trivial fix, comment on (or open) an issue first so work isn't duplicated and the approach can be agreed on.
2. **Sync with upstream:**

   ```bash
   git checkout main
   git pull upstream main
   ```

3. **Create your own branch from `main`. Never work directly on `main`.** All of your changes must live on a separate branch, and pull requests opened from a fork's `main` branch may be closed. Use a short, descriptive name:

   ```bash
   git checkout -b fix/duplicate-id-check
   ```

   Suggested prefixes: `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`.

   > **Note:** Keep your fork's `main` identical to `upstream/main`. It's only there so you can branch from an up-to-date base.

4. **Make your changes** in small, logical steps.
5. **Test manually** (see [Testing Your Changes](#testing-your-changes)).
6. **Update docs and the changelog** where relevant.
7. **Commit** with clear messages (see below).
8. **Push** to your fork and **open a pull request** against `main`.

### Commit messages

Write messages that explain *what* changed and *why*. We recommend [Conventional Commits](https://www.conventionalcommits.org/) style:

```
fix(create): reject duplicate record IDs

Previously creating a record with an existing ID could overwrite the
original entry. Check for the ID before saving and re-prompt.
```

Common types: `feat`, `fix`, `docs`, `refactor`, `chore`. Keep the subject line under ~72 characters, in the imperative mood ("add", not "added").

Keep commits focused. A pull request that mixes a bug fix, a refactor, and a formatting pass is hard to review. Split them up.

---

## Coding Guidelines

### Style

- Follow [PEP 8](https://peps.python.org/pep-0008/) for formatting and naming in new code.
- **Match the surrounding code.** If a file already has a convention, follow it rather than reformatting the whole file. Avoid sweeping style-only changes inside a functional PR.
- Use 4-space indentation and keep lines at a readable length (about 88–100 characters).
- Use descriptive names. Avoid single-letter names except for short loop counters.
- Add short docstrings to new functions explaining what they do, their arguments, and what they return.
- Comment the *why*, not the *what*. Code should explain what it does; comments should explain non-obvious decisions.

### Compatibility

- Use only the Python standard library.
- Avoid syntax or features that require a very recent Python release unless agreed on in an issue.
- Be mindful of cross-platform behavior: use `os.path` or `pathlib` for paths, avoid hard-coded path separators, and don't assume a particular terminal.

### Robustness

- Validate user input and re-prompt with a helpful message instead of crashing.
- Never lose or corrupt user data. Writes to the JSON file should leave it in a valid state, even when something goes wrong.
- Handle file errors (missing file, bad permissions, invalid JSON) with clear messages.
- Don't print stack traces for expected user mistakes.

### User-facing text

- Keep prompts and error messages short, specific, and actionable ("File does not exist", not "Error").
- Stay consistent with the existing prompt style (`>>>`, `Field: value`, `current → new`, `__end__`).

---

## Behavior You Must Preserve

These are the rules and conventions users (and `USERGUIDE.md`) rely on. If your change touches them, call it out explicitly in your pull request and update the docs and changelog.

**Schema definition**

- A field with no suffix is a scalar; `{}` marks an object; `[]` marks an array.
- `__end__` closes an object definition (and the root schema).
- Nested objects are indented automatically.
- Re-entering an existing field name in the same hierarchy removes it. Duplicate scalar/array fields are removed automatically, and removing a whole nested object asks for `y` confirmation.
- Field names may contain only alphanumeric characters and underscores (`_`). Spaces and other special characters are not permitted.
- Two fields with the same name must not coexist in the same object.
- Relative file paths are resolved to absolute paths.
- If the target file doesn't exist, the user is asked whether to create it.

**Records**

- Every record has a **unique ID**. Duplicate IDs must be rejected.
- Pressing Enter on an empty value sets `null` on create and keeps the current value on update.
- Numbers are converted to proper numeric types automatically.
- Array values are entered one per line and finished with `__end__`.
- Results from `show` are grouped by record ID and preserve the original structure.

**Commands**

- `create`, `show <path>` / `show *`, `update <ID>`, `delete <ID>`, and `cd` (change the active file).
- `delete` is permanent and leaves the schema unchanged.

Behavior that is currently *not* supported (for example, nested arrays) should be documented as such until it is deliberately implemented.

---

## Testing Your Changes

Boron does not currently ship an automated test suite, so **manual testing is required** for every change. If you'd like to introduce automated tests, see [Where Help Is Especially Welcome](#where-help-is-especially-welcome).

### Use a scratch file

Always test against a throwaway JSON file **outside the repository** (for example `/tmp/boron-test.json`, or a path in your home directory) so you never commit test data.

### Baseline smoke test

Run through the full lifecycle after any change:

1. **Start** Boron and enter a path to a **new** `.json` file. Confirm the "create file?" prompt appears and that `y` creates it.
2. **Define a schema** that includes at least one scalar, one object (with a nested object), and one array.
3. **`create`** two records. Use one record to try out `null` (empty input) values and numeric values.
4. **`show *`**, **`show <Field>`**, and **`show <Parent.Child>`** and check that the output is correct and grouped by ID.
5. **`update <ID>`**: change some values, keep some by pressing Enter, and replace array values.
6. **`delete <ID>`** and confirm the record is gone and the file is still valid JSON.
7. **Quit and restart** Boron, re-enter the same path, and confirm the cached schema is loaded automatically.
8. Open the JSON file and confirm it is valid and structured as expected.

### Edge cases to try when relevant

- Duplicate record IDs on `create`
- Duplicate field names while defining a schema (scalar, array, and object)
- Invalid field names (spaces, symbols) in a schema
- A path that doesn't end in `.json`, doesn't exist, or points to a missing directory
- A relative path versus an absolute path
- An empty file or a file containing invalid JSON
- Unknown IDs on `update` / `delete`
- Querying a field that isn't in the schema
- Very long values, Unicode input, and values that look like numbers (`007`, `1e5`, `-0`)
- Windows vs. macOS/Linux path formats (if you have access to more than one)

### Keep local state out of your commit

`cache.json` stores schemas for files you've opened, so running Boron locally can modify it. **Don't commit changes to `cache.json` that come from your own testing.** Before committing, check `git status` and `git diff` and revert anything that isn't an intentional part of your change.

In your pull request, describe **what you tested** and on **which OS / Python version**.

---

## Documentation and Changelog

Good documentation is as valuable as good code.

- **`USERGUIDE.md`**: update it whenever commands, prompts, rules, or output formats change. Keep examples accurate to the real behavior.
- **`README.md`**: update it if features or the project description change.
- **`CHANGELOG.md`**: add an entry for every user-visible change (new features, fixes, rule changes, removals). Follow the existing format, newest version at the top:

  ```markdown
  # 1.2.4 (Month DD, YYYY)

  ### Additions:

  - Short description of what was added

  ### Fixes

  - Short description of what was fixed
  ```

  Section headings used so far include *Additions*, *Removals*, *Fixes*, and *Rule Enhancement*. Reuse them where they fit. Maintainers decide the final version number and date at release time, so it's fine to propose one in your PR.

### Versioning

Boron uses a `MAJOR.MINOR.PATCH` scheme:

- **PATCH**: bug fixes and small rule clarifications
- **MINOR**: backward-compatible new functionality
- **MAJOR**: breaking changes (for example, a schema or file-format change that invalidates existing data)

Anything that could break existing JSON files or cached schemas must be clearly flagged.

---

## Reporting Bugs

Before opening an issue, please search [existing issues](https://github.com/RaktimJS/boron/issues) to see if it has already been reported.

A great bug report includes:

- **A clear title** that summarizes the problem
- **Boron version** (see `README.md` / `CHANGELOG.md`) or commit hash
- **Python version** (`python --version`) and **operating system**
- **Steps to reproduce**, as exact as possible, including the commands you typed
- **The schema** you defined (and a small sample of the JSON file, with any private data removed)
- **Expected behavior** vs. **actual behavior**
- **Output / error messages**, copied as text rather than a screenshot where possible

> **Tip:** Back up your JSON file before experimenting. `delete` is permanent, and there is no undo.

---

## Suggesting Features

Open an issue describing:

1. **The problem** you're trying to solve (not just the solution you have in mind)
2. **Your proposed approach**, with a short example of how it would look in the terminal
3. **Alternatives** you considered
4. **How it fits** the [Project Philosophy](#project-philosophy), in particular: no dependencies, no custom query language, and schema integrity preserved

Please wait for maintainer feedback before investing in a large implementation. Smaller, well-scoped proposals are much more likely to be accepted.

---

## Submitting a Pull Request

### Before you open it

- [ ] Your changes are on your own topic branch, **not** on `main`
- [ ] Your branch is up to date with `upstream/main`
- [ ] The change is focused on one purpose
- [ ] The code uses only the Python standard library
- [ ] You ran the [baseline smoke test](#baseline-smoke-test) and any relevant edge cases
- [ ] No test data, personal data, or local `cache.json` changes are included
- [ ] `USERGUIDE.md` / `README.md` are updated if behavior changed
- [ ] `CHANGELOG.md` has an entry for any user-visible change
- [ ] Commit messages are clear

### Pull request description

Please include:

- **What** the change does and **why** it's needed
- A link to the related issue (for example, `Closes #12`)
- **How you tested it** (OS, Python version, scenarios)
- **Before / after** terminal output for any change to prompts or output
- Any **trade-offs, limitations, or follow-up work**

### Size and scope

Smaller pull requests are reviewed faster and merged sooner. If your change is large, consider splitting it into a series of PRs (for example, a refactor first, then the feature that builds on it).

---

## Review Process

1. A maintainer will look at your pull request when they can. Boron is maintained by volunteers, so please be patient.
2. You may be asked for changes. This is a normal part of the process, not a rejection.
3. Push follow-up commits to the same branch; the pull request updates automatically. Please don't force-push over review comments without saying so.
4. Once approved, a maintainer will merge it, typically by squashing or rebasing.

Not every contribution will be accepted, particularly when it conflicts with the project's philosophy or scope. When that happens, we'll try to explain why. Please don't take it personally.

---

## Where Help Is Especially Welcome

If you're looking for somewhere to start, these areas have clear room for improvement. Please open an issue to discuss before starting on anything non-trivial.

**Documentation**

- Keep `USERGUIDE.md` in sync with the latest rules. Parts of it still reference v1.1 behavior (for instance, notes about nested arrays and the delete prompt), and some examples use field names with spaces even though field names are now limited to alphanumeric characters and underscores.
- Document the `cd` command in more detail.
- Add more worked examples (different schemas, deeper nesting, array-heavy data).

**Safety and usability**

- A confirmation prompt before `delete` (deletion is currently immediate and permanent).
- Clearer, more consistent error messages for invalid paths, invalid JSON files, and unknown IDs or fields.
- Safer file writes, so a failure partway through never leaves a half-written file.

**Features** *(discuss first)*

- Support for nested arrays.
- Optional, opt-in stricter type validation (the current behavior is flexible with automatic conversion).
- Better handling of long or large JSON files.

**Quality**

- Introducing an automated test suite using the standard library's `unittest`, in keeping with the zero-dependency goal.
- Cross-platform testing and fixes (Windows, macOS, Linux).
- Small refactors that improve modularity without changing behavior.

---

## Security

If you discover a security issue (for example, something that allows unintended file access or overwriting), please **do not** open a public issue. Instead, use GitHub's private vulnerability reporting on the repository's [Security tab](https://github.com/RaktimJS/boron/security) if it's available, or contact the maintainer directly through their GitHub profile ([@RaktimJS](https://github.com/RaktimJS)). Include enough detail to reproduce the problem, and allow reasonable time for a fix before disclosing it publicly.

---

## License

Boron is licensed under the [MIT License](LICENSE). By submitting a contribution, you agree that your work will be released under the same license.

---

## Questions?

Not sure about something? Open an issue on [GitHub](https://github.com/RaktimJS/boron/issues) and ask. No question is too small, and your questions often point to places where the docs can be better. I'm also open to emails at raktimjyoti.26bcs10303@sst.scaler.com. Please make sure that you are sending emails with an @sst.scaler.com email address if you are an SST student

Thank you for helping make Boron better! 🧪
