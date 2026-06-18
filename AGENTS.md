# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Note:** `AGENTS.md` at the repo root is maintained as a byte-for-byte identical copy of this file for other AI tooling. Any edit here must be mirrored there.

## Project architecture and context

### Monorepo structure

This is a Python monorepo with multiple independently versioned packages that use `uv`. Python `>=3.10,<4.0` is required (tested through 3.14).

```txt
langchain/
├── libs/
│   ├── core/             # `langchain-core` primitives and base abstractions
│   ├── langchain/        # `langchain-classic` (legacy, no new features; imports as `langchain_classic`)
│   ├── langchain_v1/     # Actively maintained `langchain` package (imports as `langchain`)
│   ├── partners/         # Third-party integrations (one package per provider)
│   ├── text-splitters/   # Document chunking utilities
│   ├── standard-tests/   # Shared test suite for partner integrations
│   ├── model-profiles/   # Model configuration profiles + `langchain-profiles` CLI
├── .github/              # CI/CD workflows and templates
├── .vscode/              # VSCode IDE standard settings and recommended extensions
└── README.md             # Information about LangChain
```

- **Core layer** (`langchain-core`): Base abstractions, interfaces, and protocols (`runnables`, `language_models`, `messages`, `prompts`, `output_parsers`, `embeddings`, `documents`, `callbacks`, etc.). Users should not need to know about this layer directly.
- **Implementation layer** (`langchain` → `libs/langchain_v1/`): Concrete implementations and high-level public utilities. **Hard-depends on `langgraph>=1.2.4,<1.3.0`** — agents are built on top of LangGraph for durable execution, streaming, HITL, and persistence.
- **Integration layer** (`partners/`): One package per provider. Current partners in this repo: `anthropic`, `chroma`, `deepseek`, `exa`, `fireworks`, `groq`, `huggingface`, `mistralai`, `nomic`, `ollama`, `openai`, `openrouter`, `perplexity`, `qdrant`, `xai`. Note that this monorepo is not exhaustive of all LangChain integrations; some are maintained in separate repos (e.g. `langchain-ai/langchain-google`, `langchain-ai/langchain-aws`), usually cloned as siblings so you can navigate to `../langchain-google/` from here.
- **Testing layer** (`standard-tests/`): Standardized integration tests for partner integrations.

### Inside `langchain` (`libs/langchain_v1/langchain/`)

The actively maintained package surfaces a small, focused public API:

- `agents/` — Agent construction: `factory.py` (`create_agent`), `structured_output.py`, `_subagent_transformer.py`, and `middleware/` (the composable middleware stack).
- `chat_models/` — `init_chat_model()` entry point and provider routing.
- `tools/`, `embeddings/`, `messages/`, `rate_limiters.py` — supporting public surface.

When asked to change "langchain", assume `libs/langchain_v1/` unless the user explicitly names the legacy package.

### Development tools & commands

- `uv` – Fast Python package installer and resolver (replaces pip/poetry)
- `make` – Per-package task runner (each `libs/*` package has its own `Makefile`)
- `ruff` – Fast Python linter and formatter
- `mypy` – Static type checking
- `pytest` – Testing framework

This monorepo uses `uv` for dependency management. Local development uses editable installs via `[tool.uv.sources]`. Each package in `libs/` has its own `pyproject.toml` and `uv.lock`.

**There is no root-level `Makefile` for test/lint/format.** `libs/Makefile` only contains cross-package `lock` and `check-lock` targets. All other `make` targets live inside each package and operate **only on that package**.

#### Setup

```bash
# From inside the package you're working on (e.g. libs/langchain_v1/)
uv sync --all-groups          # install all dependency groups
uv sync --group test          # install only the test group
```

#### Per-package commands (run from inside `libs/<package>/`)

```bash
make test                     # unit tests (langchain_v1 also starts/stops Postgres+Redis via docker compose)
make test_fast                # skip docker services, in-memory only (langchain_v1)
make test TEST_FILE=tests/unit_tests/test_foo.py   # single test path
make test_watch               # pytest-watcher loop
make extended_tests           # only @pytest.mark.requires-extended tests
make integration_tests        # tests/integration_tests (network permitted)
make coverage                 # unit tests + coverage report
make lint                     # ruff check + ruff format --diff + mypy
make format                   # ruff format + ruff check --fix
make type                     # mypy only
make check_version            # verify version consistency between pyproject.toml and source
```

To run a target on a package from the repo root without `cd`-ing:

```bash
make -C libs/langchain_v1 format
make -C libs/core lint
make -C libs/partners/openai test
```

Direct `pytest` invocation works too, but the `make` targets add important flags (`--disable-socket --allow-unix-socket`, snapshot updates, env stripping for tracing vars) that plain `pytest` will not — prefer `make`.

#### Network isolation in unit tests

Unit-test `make` targets pass `--disable-socket --allow-unix-socket` and unset `LANGCHAIN_TRACING_V2` / `LANGSMITH_*` / `LANGCHAIN_API_KEY`. Any unit test that attempts a real network call will fail. Mock external dependencies or move the test to `tests/integration_tests/`.

#### Cross-package lockfiles

```bash
# From libs/
make lock          # regenerate uv.lock for core/text-splitters/langchain/langchain_v1/model-profiles
make check-lock    # verify all lockfiles are up-to-date (CI checks this)
```

#### Pre-commit hooks

`.pre-commit-config.yaml` runs format + lint scoped to whichever package(s) you touched, plus `check_version` for `core`, `langchain_v1`, and `anthropic`. It also blocks direct commits to `master` (`no-commit-to-branch`). Install once with `pre-commit install`; hooks then run on every commit.

#### Key config files

- `pyproject.toml` (per package): dependencies, optional extras, dependency groups
- `uv.lock` (per package): locked dependencies for reproducible builds
- `Makefile` (per package): test/lint/format/test targets
- `.pre-commit-config.yaml` (repo root): cross-package format/lint on commit
- `.mcp.json` (repo root): configures `docs-langchain` and `reference-langchain` MCP servers

#### PR and commit titles

Follow Conventional Commits. See `.github/workflows/pr_lint.yml` for allowed types and scopes. All titles must include a scope with no exceptions — even for the main `langchain` package.

- Start the text after `type(scope):` with a lowercase letter, unless the first word is a proper noun (e.g. `Azure`, `GitHub`, `OpenAI`) or a named entity (class, function, method, parameter, or variable name).
- Wrap named entities in backticks so they render as code. Proper nouns are left unadorned.
- Keep titles short and descriptive — save detail for the body.

Examples:

```txt
feat(langchain): add new chat completion feature
fix(core): resolve type hinting issue in vector store
chore(anthropic): update infrastructure dependencies
feat(langchain): `ls_agent_type` tag on `create_agent` calls
fix(openai): infer Azure chat profiles from model name
```

#### Branch naming

Branches should be prefixed `<github-username>/<scope>/<short-description>`:

- `<github-username>` — the author's GitHub login (e.g. `mdrxy`).
- `<scope>` — the same scope used in the Conventional Commit title (`core`, `langchain`, partner name, `infra`, `docs`, etc.).
- `<short-description>` — kebab-case, brief, no trailing slash.

Examples:

```txt
mdrxy/anthropic/normalize-tool-call-ids
mdrxy/core/vector-store-type-hints
mdrxy/infra/agents-md-branch
```

#### PR descriptions

The description *is* the summary — do not add a `# Summary` header.

- When the PR closes an issue, lead with the closing keyword on its own line at the very top, followed by a horizontal rule and then the body:

  ```txt
  Closes #123

  ---

  <rest of description>
  ```

  Only `Closes`, `Fixes`, and `Resolves` auto-close the referenced issue on merge. `Related:` or similar labels are informational and do not close anything.

- Explain the *why*: the motivation and why this solution is the right one. Limit prose.
- Write for readers who may be unfamiliar with this area of the codebase. Avoid insider shorthand and prefer language that is friendly to public viewers — this aids interpretability.
- Do **not** cite line numbers; they go stale as soon as the file changes.
- Rarely include full file paths or filenames. Reference the affected symbol, class, or subsystem by name instead.
- Wrap class, function, method, parameter, and variable names in backticks.
- Skip dedicated "Test plan" or "Testing" sections in most cases. Mention tests only when coverage is non-obvious, risky, or otherwise notable.
- Call out areas of the change that require careful review.
- Add a brief disclaimer noting AI-agent involvement in the contribution.

## Core development principles

### Maintain stable public interfaces

CRITICAL: Always attempt to preserve function signatures, argument positions, and names for exported/public methods. Do not make breaking changes.
You should warn the developer for any function signature changes, regardless of whether they look breaking or not.

**Before making ANY changes to public APIs:**

- Check if the function/class is exported in `__init__.py`
- Look for existing usage patterns in tests and examples
- Use keyword-only arguments for new parameters: `*, new_param: str = "default"`
- Mark experimental features clearly with docstring warnings (using MkDocs Material admonitions, like `!!! warning`)

Ask: "Would this change break someone's code if they used it last week?"

### Code quality standards

All Python code MUST include type hints and return types.

```python title="Example"
def filter_unknown_users(users: list[str], known_users: set[str]) -> list[str]:
    """Single line description of the function.

    Any additional context about the function can go here.

    Args:
        users: List of user identifiers to filter.
        known_users: Set of known/valid user identifiers.

    Returns:
        List of users that are not in the `known_users` set.
    """
```

- Use descriptive, self-explanatory variable names.
- Follow existing patterns in the codebase you're modifying
- Attempt to break up complex functions (>20 lines) into smaller, focused functions where it makes sense

### Testing requirements

Every new feature or bugfix MUST be covered by unit tests.

- Unit tests: `tests/unit_tests/` (no network calls allowed)
- Integration tests: `tests/integration_tests/` (network calls permitted)
- We use `pytest` as the testing framework; if in doubt, check other existing tests for examples.
- The testing file structure should mirror the source code structure.

**Checklist:**

- [ ] Tests fail when your new logic is broken
- [ ] Happy path is covered
- [ ] Edge cases and error conditions are tested
- [ ] Use fixtures/mocks for external dependencies
- [ ] Tests are deterministic (no flaky tests)
- [ ] Does the test suite fail if your new logic is broken?

### Security and risk assessment

- No `eval()`, `exec()`, or `pickle` on user-controlled input
- Proper exception handling (no bare `except:`) and use a `msg` variable for error messages
- Remove unreachable/commented code before committing
- Race conditions or resource leaks (file handles, sockets, threads).
- Ensure proper resource cleanup (file handles, connections)

### Documentation standards

Use Google-style docstrings with Args section for all public functions.

```python title="Example"
def send_email(to: str, msg: str, *, priority: str = "normal") -> bool:
    """Send an email to a recipient with specified priority.

    Any additional context about the function can go here.

    Args:
        to: The email address of the recipient.
        msg: The message body to send.
        priority: Email priority level.

    Returns:
        `True` if email was sent successfully, `False` otherwise.

    Raises:
        InvalidEmailError: If the email address format is invalid.
        SMTPConnectionError: If unable to connect to email server.
    """
```

- Types go in function signatures, NOT in docstrings
  - If a default is present, DO NOT repeat it in the docstring unless there is post-processing or it is set conditionally.
- Focus on "why" rather than "what" in descriptions
- Document all parameters, return values, and exceptions
- Keep descriptions concise but clear
- Ensure American English spelling (e.g., "behavior", not "behaviour")
- Do NOT use Sphinx-style double backtick formatting (` ``code`` `). Use single backticks (`` `code` ``) for inline code references in docstrings and comments.

#### Model references in docs and examples

Always use the latest generally available (GA) models when referencing LLMs in docstrings and illustrative code snippets. Avoid preview or beta identifiers unless the model has no GA equivalent. Outdated model names signal stale code and confuse users.

Before writing or updating model references, verify current model IDs against the provider's official docs. Do not rely on memorized or cached model names — they go stale quickly.

Changing **shipped default parameter values** in code (e.g., a `model=` kwarg default in a class constructor) may constitute a breaking change — see "Maintain stable public interfaces" above. This guidance applies to documentation and examples, not code defaults.

For model *profile data* (capability flags, context windows), use the `langchain-profiles` CLI described below.

## Model profiles

Model profiles are generated using the `langchain-profiles` CLI in `libs/model-profiles`. The `--data-dir` must point to the directory containing `profile_augmentations.toml`, not the top-level package directory.

```bash
# Run from libs/model-profiles
cd libs/model-profiles

# Refresh profiles for a partner in this repo
uv run langchain-profiles refresh --provider openai --data-dir ../partners/openai/langchain_openai/data

# Refresh profiles for a partner in an external repo (requires echo y to confirm)
echo y | uv run langchain-profiles refresh --provider google --data-dir /path/to/langchain-google/libs/genai/langchain_google_genai/data
```

Example partners with profiles in this repo:

- `libs/partners/openai/langchain_openai/data/` (provider: `openai`)
- `libs/partners/anthropic/langchain_anthropic/data/` (provider: `anthropic`)
- `libs/partners/perplexity/langchain_perplexity/data/` (provider: `perplexity`)

The `echo y |` pipe is required when `--data-dir` is outside the `libs/model-profiles` working directory.

## CI/CD infrastructure

### Release process

Releases are triggered manually via `.github/workflows/_release.yml` with `working-directory` and `release-version` inputs.

### PR labeling and linting

**Title linting** (`.github/workflows/pr_lint.yml`)

**Auto-labeling:**

- `.github/workflows/pr_labeler.yml` – Unified PR labeler (size, file, title, external/internal, contributor tier)
- `.github/workflows/pr_labeler_backfill.yml` – Manual backfill of PR labels on open PRs
- `.github/workflows/auto-label-by-package.yml` – Issue labeling by package
- `.github/workflows/tag-external-issues.yml` – Issue external/internal classification

### Adding a new partner to CI

When adding a new partner package, update these files:

- `.github/ISSUE_TEMPLATE/*.yml` – Add to package dropdown
- `.github/dependabot.yml` – Add dependency update entry
- `.github/scripts/pr-labeler-config.json` – Add file rule and scope-to-label mapping
- `.github/workflows/_release.yml` – Add API key secrets if needed
- `.github/workflows/auto-label-by-package.yml` – Add package label
- `.github/workflows/check_diffs.yml` – Add to change detection
- `.github/workflows/integration_tests.yml` – Add integration test config
- `.github/workflows/pr_lint.yml` – Add to allowed scopes

## GitHub Actions & Workflows

This repository requires actions to be pinned to a full-length commit SHA. Attempting to use a tag will fail. Use the `gh` cli to query. Verify tags are not annotated tag objects (which would need dereferencing).

## Documentation & MCP servers

`.mcp.json` configures two HTTP MCP servers, available to MCP-aware tooling:

- `docs-langchain` (`https://docs.langchain.com/mcp`) — conceptual guides, tutorials, how-to.
- `reference-langchain` (`https://reference.langchain.com/mcp`) — generated API reference for classes/functions/symbols.

When you need an authoritative signature or behavior detail, prefer these over memory or web search. For local doc source, check `../docs/` (sibling repo `langchain-ai/docs`) if cloned.

## Additional resources

- **Documentation:** https://docs.langchain.com/oss/python/langchain/overview
- **API reference:** https://reference.langchain.com/python
- **Contributing Guide:** https://docs.langchain.com/oss/python/contributing/overview
