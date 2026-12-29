# Support

Thanks for using this project. This document explains where to get help.

## Support channels

Use the channels you actively support (replace placeholders; remove any that do not apply). If you use **Issues only**, keep the GitHub Issues row and remove the rest.

| Channel | Use for | Link / contact |
|---|---|---|
| GitHub Discussions | Questions, ideas, usage help (preferred for Q&A) | https://github.com/<OWNER>/<REPO>/discussions |
| GitHub Issues (Issues only) | Bug reports, feature requests, and/or questions | https://github.com/<OWNER>/<REPO>/issues |
| Email | Private or non-GitHub inquiries | <SUPPORT_EMAIL> |
| Discord | Community chat / quick questions | <DISCORD_INVITE_URL> |
| Stack Overflow | Programming questions (use project tag) | https://stackoverflow.com/questions/tagged/<STACK_OVERFLOW_TAG> |

## Before asking for help

- Read the [README](https://github.com/<OWNER>/<REPO>#readme) and project documentation.
- Search existing [issues](https://github.com/<OWNER>/<REPO>/issues) and [discussions](https://github.com/<OWNER>/<REPO>/discussions).
- Confirm you are on a supported version (see below).

## Bug reports

Please include:

- Package version (`pip show <PACKAGE_NAME>` or release/tag)
- Python version (`python --version`) and OS
- Minimal reproducible example
- Expected vs. actual behavior
- Relevant logs/tracebacks

Report bugs here: https://github.com/<OWNER>/<REPO>/issues/new

## Feature requests

Please describe the use case/problem, proposed solution, and alternatives considered.

Request features here: https://github.com/<OWNER>/<REPO>/issues/new

## Supported Python versions

Supported Python versions are defined by the project configuration and CI:

- **Package compatibility (source of truth):** `requires-python` in [`pyproject.toml`](https://github.com/<OWNER>/<REPO>/blob/main/pyproject.toml)
- **Routinely tested versions/platforms:** CI workflow(s) and test matrix in [`.github/workflows/`](https://github.com/<OWNER>/<REPO>/tree/main/.github/workflows) (for example, the project test/lint workflow)

Support is best-effort. Compatibility, fixes, and response times are not guaranteed for versions/platforms outside the declared `pyproject.toml`/CI matrix.

## Security issues

Please do **not** report security vulnerabilities in public issues.

- Security policy: [`SECURITY.md`](https://github.com/<OWNER>/<REPO>/blob/main/SECURITY.md) or <SECURITY_POLICY_URL>
- Private contact: <SECURITY_CONTACT_EMAIL>
- Private vulnerability reporting (if enabled): https://github.com/<OWNER>/<REPO>/security/advisories/new

## Support scope

This project is maintained on a best-effort basis. Responses and resolutions depend on maintainer/community availability and are not guaranteed within a specific timeline.
