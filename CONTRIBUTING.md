# Contributing to python_package

Thanks for your interest in contributing. Contributions of all sizes are welcome, including bug reports, documentation improvements, tests, and code changes.

## Before you start

- Search existing [issues](../../issues) and [pull requests](../../pulls) to avoid duplicates.
- For small fixes (typos, obvious bugs), feel free to open a pull request.
- For larger changes or new features, please open an issue first to discuss the approach and scope.
- If you plan to work on an issue, leave a comment so others know it is in progress.

## Ways to contribute

- **Report bugs:** Open an issue with a clear description.
- **Suggest enhancements:** Open an issue describing the problem you want to solve and your proposed solution.
- **Improve docs:** Fix unclear or missing documentation.
- **Submit code:** Open a pull request that addresses an issue or a clearly scoped improvement.

## Reporting bugs

When filing a bug report, please include:

- A clear, descriptive title
- What you expected to happen
- What actually happened (including error messages or tracebacks)
- Steps to reproduce, ideally with a minimal runnable example
- Your environment (OS, Python version, package version)

## Suggesting enhancements

When proposing a feature, please include:

- The use case or problem you are trying to solve
- The proposed behavior or API
- Any alternatives you considered
- Whether you are willing to help implement it

## Development setup

1. Fork the repository and clone your fork.
2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```

3. Install dependencies (update this command to match the project's packaging setup):

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   # or, if the project uses pyproject.toml:
   # pip install -e ".[dev]"
   ```

4. Create a branch for your change:

   ```bash
   git checkout -b <short-descriptive-branch-name>
   ```

## Running checks

Before opening a pull request, run the relevant checks locally (update these commands to match the project's tooling):

```bash
# Tests
python -m pytest

# Lint / format (if configured)
# python -m ruff check .
# python -m ruff format .
```

Please add or update tests for behavior changes when applicable.

## Pull request guidelines

- Keep pull requests focused on a single change.
- Reference the related issue in the PR description (for example, `Fixes #123`).
- Describe **what** changed and **why**.
- Include tests for bug fixes and new behavior when possible.
- Make sure checks pass locally before requesting review.
- Do not include unrelated refactors or formatting-only changes in the same PR.
- If your change affects user-facing behavior or public API, call that out clearly in the PR description.

## Code style

- Follow the existing style and structure of the codebase.
- Prefer clear, readable code and small, reviewable changes.
- Add or update docstrings/comments only where they help explain non-obvious behavior.
- Use type hints where they fit the project's conventions.

## Commit messages

- Write clear commit messages that explain the reason for the change.
- Consider using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format (for example, `docs: add contributing guidelines`).
- Keep commits logically scoped; maintainers may squash on merge depending on repository settings.

## Questions

If you are unsure how to proceed, open an issue with your question or proposal and include as much context as you can.

## License

By contributing, you agree that your contributions will be licensed under the same license as this repository (see [LICENSE](LICENSE)).
