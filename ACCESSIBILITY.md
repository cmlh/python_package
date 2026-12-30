# Accessibility

We want everyone to be able to use and contribute to this Python package, including people who use screen readers, Braille displays, screen magnifiers, high-contrast themes, voice control, or only a keyboard.

This page explains our accessibility priorities, supported environments, known barriers and workarounds, how to report an accessibility issue, and what to expect after you report one.

<!-- Template instructions
- Edit this root file only. `.github/ACCESSIBILITY.md` and `docs/ACCESSIBILITY.md` are symbolic links to this file, so editing this file updates all locations GitHub checks.
- Instructions like this one are stored in HTML comments and do not appear when GitHub renders the page on the Accessibility tab.
- Before publishing in a package repository, replace `OWNER/REPO` in links and replace bracketed placeholders such as **[maintainer name or team]** with real values.
- Remove sections, bullets, or examples that do not apply to your package (for example, terminal items for a pure library, or web items if you only publish a command-line tool).
- Use plain language and describe user experiences rather than legal language or standards codes. Never claim WCAG conformance, assistive-technology testing, or automated checks that have not actually been performed.
-->

## Priorities

<!-- Describe the outcomes your package prioritizes and how you work toward them. If you name a WCAG version and level as a target, state clearly that it is an aspirational goal rather than a verified conformance claim. Only claim conformance after an evaluation, and identify the evaluated scope, date, method, and evaluator. Tailor the bullets below to the interfaces your package ships: Python library API, command-line interface (CLI), interactive terminal UI (TUI), documentation site, notebooks, or web/desktop GUI. -->

- **Accessibility target:** For our documentation site and any web-based user interface, we work toward [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/). This target guides our work and is not a claim of verified conformance.
- **Plain-text terminal output:** Command-line output makes sense as plain text, remains readable when written to a file or piped to another program, and does not require animated redraws or cursor positioning to understand the result.
- **Color and motion preferences:** Color and animation can be turned off, and color is never the only way to communicate status, severity, or errors.
- **Keyboard and non-interactive use:** Commands can be run from the keyboard alone, and every interactive prompt has a non-interactive option so a task can be completed without navigating menus or answering prompts.
- **Screen reader and Braille compatibility:** Status messages carry text labels, structured or plain-text output is available where tables or rich formatting would be hard to follow, and documentation uses a logical heading structure.
- **Readable documentation and code examples:** Documentation uses plain language where possible, descriptive link text, meaningful alternative text for images, and text alternatives for diagrams, charts, and terminal recordings.

<!-- Optional: If your package has specific accessibility flags, settings, or environment variables (for example, a setting to disable spinners or rich tables), document them here in a subsection with exact commands and examples, modeled on https://github.com/cli/cli/blob/trunk/.github/ACCESSIBILITY.md. -->

## Contributor expectations

<!-- Describe the accessibility guardrails that apply to contributions, including testing, documentation, and continuous integration checks. Name specific automated tools in this section only when the project actually runs them (suggested candidates to add once configured: pytest checks on CLI output, or axe-core / GitHub Accessibility Scanner for built documentation HTML at https://github.com/github/accessibility-scanner). Explain what evidence contributors should include with user-facing changes. Link CONTRIBUTING.md here once it exists. -->

If you contribute code or documentation, please follow these guardrails so we do not introduce or worsen barriers:

- **Command-line and library behavior**
  - Write human-readable messages to standard output or standard error as plain text, and separate data from diagnostic logging so scripts and assistive tools can parse output reliably.
  - Respect `NO_COLOR` and `CLICOLOR=0` and do not emit ANSI color or cursor-control sequences when output is redirected to a file or pipe (check `sys.stdout.isatty()` or use console library settings that do this automatically).
  - Never rely on color or animation alone to signal success, failure, warnings, or progress. Pair color with a word (such as `INFO`, `WARNING`, or `ERROR`) or a distinct text marker.
  - Provide flags for every interactive prompt so every workflow can run non-interactively, and document all flags in `--help`.
  - For tables or rich-formatted results, provide or document a plain-text or structured format (such as JSON or CSV) that is easier for screen readers and scripts to consume.
  - Avoid full-screen terminal interfaces that redraw the whole screen for essential tasks, or provide an equivalent plain command-line mode.
- **Documentation and content**
  - Use a logical heading hierarchy without skipping levels, real Markdown lists, and tables with clear row and column headers.
  - Write descriptive link text that makes sense out of context (avoid "click here" or "read more").
  - Provide meaningful `alt` text for informative images, leave decorative images with empty alt text, and follow the [W3C alt text decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/).
  - Include a nearby text description for complex diagrams, architecture charts, data plots, and terminal screenshots or recordings, so readers do not have to interpret the image alone.
  - Do not rely on color alone in syntax highlighting, charts, or diagrams to carry meaning.
  - Provide captions and transcripts for videos.
- **Web, notebook, or graphical interfaces (if applicable)**
  - Use semantic HTML or native widget controls so names, roles, states, and values are exposed to assistive technology.
  - Make every action operable by keyboard with a visible focus indicator and no keyboard traps.
  - Announce dynamic errors, validation results, and completion status in text without requiring sight or sound.
  - Respect reduced-motion and high-contrast preferences, and ensure content remains usable at 200% zoom and narrow widths.
- **Testing and pull request evidence**
  - Run the project's existing test suite for your change.
  - For terminal or CLI changes, check plain-text and non-color output (for example with `NO_COLOR=1` and piped output) in addition to normal terminal rendering.
  - For interactive or web changes, complete the affected task using only a keyboard and describe the steps you tried in the pull request.
  - In the pull request description, state what you tested, what you did not test (for example, untested screen readers), and any known remaining limitations. Do not claim accessibility testing you did not perform.

## Reporting accessibility issues

<!-- Provide a direct, accessible way to report a barrier or request help. Replace `OWNER/REPO` below with the GitHub owner and repository name. GitHub adds an `accessibility` issue label to new repositories by default; if your repository predates that or you prefer an issue template, create an accessibility issue form in `.github/ISSUE_TEMPLATE/accessibility.yml` and update the link. Make screenshots and recordings optional and do not require disability disclosure. -->

If something in this package, its command-line tools, or its documentation is hard or impossible for you to use, please tell us. We treat accessibility reports as valuable expertise, not complaints.

1. **[Open an accessibility issue](https://github.com/OWNER/REPO/issues/new?labels=accessibility)** on GitHub. If the issue form itself is difficult to use with your setup, any plain [new issue](https://github.com/OWNER/REPO/issues/new) works too.
2. If GitHub itself is a barrier for you, contact **[maintainer email or alternative contact channel]** instead. Remove or update this line to match the contact method your project supports.
3. Include as much of the following as you can. Only the description of what went wrong is required:
   - What you were trying to do and what happened instead.
   - The affected command, Python API, documentation page URL, or feature.
   - Steps to reproduce, including the exact command and relevant options.
   - Package version and Python version (for example, the output of `python --version` and your package's version flag or `pip show`).
   - Your operating system, terminal application, and shell (if reporting a command-line issue).
   - Any assistive technology or accessibility settings you use (such as screen reader name and version, Braille display, screen magnifier, high contrast, or reduced motion), with versions if you know them.
   - A screenshot, text capture, or recording, **only if you are comfortable sharing one**.

You never need to tell us about a disability, diagnosis, or other personal medical information.

### Severity

<!-- Maintainers assign or confirm severity during triage; reporters do not need to choose a level when reporting. Keep these definitions consistent with any issue template or priority labels your project uses. -->

You do not have to pick a severity when you report a barrier. Maintainers will classify it during triage using these definitions:

- **Critical:** Prevents you from completing a core task and has no workaround. For example, a command cannot be run without an inaccessible interactive prompt, or a core documentation page cannot be read with a screen reader at all.
- **Serious:** Causes significant difficulty completing a task, but a workaround exists. For example, results are hard to interpret because meaning is conveyed by color, but a structured output format is available.
- **Moderate:** Causes an inconsistent or frustrating experience without blocking task completion. For example, a secondary documentation page has unclear headings or a poorly structured table.
- **Minor:** A small issue with minimal impact on completing tasks. For example, a non-descriptive link phrase or a redundant decorative symbol in an uncommon output message.

### How we respond

<!-- Use commitments your project can consistently uphold. Explain acknowledgement, status updates, workarounds, and opportunities for the reporter to verify a fix. -->

- We will acknowledge your report respectfully and constructively, and we will not ask you to prove or explain a disability.
- We will explain next steps and ask for more details only if we need them to reproduce or understand the barrier.
- Where possible, we will share an available workaround while a fix is in progress.
- We will post updates when the status or expected timeline changes, and link the pull request that fixes the issue so you can follow progress.
- When a fix is ready, we will ask if you are willing to confirm that it resolves the barrier for you before or shortly after closing the issue.
- We will thank you for helping improve the project.

### Resolution expectations

<!-- Adjust these sample timelines to match your team's real capacity, or replace them with honest non-binding language (for example: "This is a volunteer-maintained project, so we cannot promise fix dates, but critical barriers take priority over new features"). Explain when targets begin and how delays will be communicated. -->

After triage, maintainers confirm a severity and target timeframe. Timeframes start when the issue is opened:

- **Critical:** First response within 7 days; fix or documented workaround targeted within 30 days.
- **Serious:** First response within 14 days; fix or documented workaround targeted within 60 days.
- **Moderate:** Prioritized alongside regular bug fixes and maintenance based on user impact.
- **Minor:** Addressed during routine maintenance or welcomed as a community pull request.

If we cannot meet a target, we will explain the delay in the issue, share any known workaround, and provide a revised estimate where we have one.

## Ownership and maintenance

<!-- Name the maintainer, team, or role responsible for accessibility. Include the review cadence and how ownership transfers when responsibilities change. -->

Accessibility is owned by **[maintainer name, GitHub handle, or team]**.

### Responsibilities

The accessibility owner is responsible for:

- Triaging issues with the `accessibility` label and confirming severity and priority.
- Tracking known barriers and linking them from this page or the issue tracker.
- Sharing status updates and raising unresolved accessibility risks with project maintainers.
- Reviewing this statement at least once a year, when accessibility-relevant features change, and when known barriers are fixed or discovered.
- Passing this responsibility to a named maintainer or team if ownership changes.

## Supported environments

<!-- List the Python versions, operating systems, terminals, input methods, browsers, and assistive technologies the project supports or has tested. Include versions where useful, note partial support, and clearly separate combinations that have been tested from those that have not been evaluated. Do not imply support for untested assistive technology combinations. -->

This package is a Python library and/or command-line tool. How accessible its output feels depends partly on your terminal emulator, shell, and assistive technology.

- **Operating systems:** Windows, macOS, and Linux. (Update this list and add versions to match the platforms your CI actually tests.)
- **Python versions:** The Python versions declared as supported by this package's packaging metadata. (Keep this aligned with `requires-python` in `pyproject.toml`.)
- **Terminals and shells:** Modern terminals on supported operating systems. Screen-reader and Braille users may have a better experience in a native console or terminal without custom prompt hooks; report any terminal-specific problems you encounter.
- **Assistive technology:** We have **not** yet completed systematic testing across specific screen readers or Braille displays. Feedback from users of NVDA, JAWS, VoiceOver, Orca, TalkBack, screen magnifiers, and Braille displays is especially welcome. (Replace this sentence with exact tested combinations, versions, and test dates once evaluations have been performed.)
- **Documentation site (if applicable):** Current desktop and mobile versions of Chrome, Edge, Firefox, and Safari, rendered by our documentation generator. (Remove if the package has no documentation website, or name the generator/theme once chosen.)

## Known limitations

<!-- Describe known barriers in terms of the affected user experience (for example, "tables printed by the list command are hard to navigate with a screen reader"), rather than standards codes. Include available workarounds or equivalent access and link to tracked issues. Do not claim that no barriers exist just because none have been documented yet; describe what has been tested instead.

Examples you can adapt once verified in your package:
- Tables and box-drawing panels: Rich tables, borders, and multi-column layouts can be read out of order or with excessive punctuation by some screen readers. Workaround: a JSON, CSV, or plain-text output option (link exact flag and tracking issue).
- Spinners, progress bars, and interactive prompts: Redrawing lines several times a second can overwhelm screen readers, and custom prompts may not announce choices clearly. Workaround: disabling animation, using non-interactive flags, or TERM=dumb if your package supports it (link exact setting).
- Git Bash / MinTTY on Windows: Cursor-addressing or escape-sequence output may display stray characters in some terminal setups (link tracking issue).
- Third-party badges or widgets in documentation: Badge SVGs or embedded third-party widgets may not announce cleanly with screen readers (workaround: repeat badge status in adjacent text). -->

Known barriers reported and confirmed by maintainers are tracked in [open issues labeled `accessibility`](https://github.com/OWNER/REPO/issues?q=is%3Aissue+state%3Aopen+label%3Aaccessibility).

This page does not currently list specific unresolved package barriers because a full accessibility evaluation has not yet been recorded here. That is not a claim that no barriers exist. When limitations are confirmed, we document them here in terms of the affected user experience along with any available workaround and a link to the tracking issue.

**Found a barrier not listed above?** Please [report it](#reporting-accessibility-issues) so we can document the limitation and share a workaround.

## Feedback

<!-- Explain how users and contributors can suggest improvements to this statement or the project's accessibility practices. Direct active accessibility barriers to the reporting process above. -->

Accessibility is an ongoing practice, not a one-time checklist. If you have suggestions for improving this statement or how we approach accessibility, please open an issue or pull request. To report an active accessibility barrier or request help, please use [Reporting accessibility issues](#reporting-accessibility-issues).
