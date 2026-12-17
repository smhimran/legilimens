<div align="center">

# Legilimens

**Every diff has its secrets.**

Multi-agent, multi-perspective code review for Claude Code.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757)](https://code.claude.com/docs/en/skills)

[Quick start](#quick-start) · [Review lenses](#review-lenses) · [How it works](#how-it-works) · [Contributing](CONTRIBUTING.md)

</div>

A single reviewer can miss things that another reviewer would catch. **Legilimens** brings your existing review skills and engineering principles together, runs them as separate subagents in parallel, and consolidates their findings into one review.

You choose the reviewers. Each gets its own lens. Legilimens brings their findings together.

## Quick start

Requires [Claude Code](https://code.claude.com/) with subagent access and Git for local reviews. For pull requests, Claude also needs read access to the target PR and its changes (for example, through an authenticated GitHub CLI or an available GitHub integration).

Install once for all your projects:

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/smhimran/legilimens.git ~/.claude/skills/legilimens
```

Start Claude Code in the repository you want to review, then run:

```text
/legilimens setup
```

Choose from the installed review skills and suggested engineering lenses, or add your own. Save the configuration personally or share it with your team. Then run:

```text
/legilimens
```

No extra review skills are required: plain-focus reviewers work out of the box. Legilimens itself is a Markdown skill, not a separate server or CLI.

### Usage

| Command (inside Claude Code) | What it reviews |
| --- | --- |
| `/legilimens setup` | Configure lenses without starting a review |
| `/legilimens` | Current branch relative to the default branch, falling back to uncommitted changes if that diff is empty |
| `/legilimens 123` | Pull request #123 |
| `/legilimens https://github.com/owner/repo/pull/123` | A specific pull request |
| `/legilimens main..feature` | A Git revision range |
| `/legilimens just security and KISS on 123` | A one-off review with only those lenses |

### Update

```sh
git -C ~/.claude/skills/legilimens pull --ff-only
```

If the command is not visible after installation, restart Claude Code and verify that the directory contains `SKILL.md`.

## How it works

```mermaid
flowchart TD
    A["PR / branch / diff"] --> B["Legilimens: resolve target + lenses"]
    B --> C["Correctness"]
    B --> D["Security"]
    B --> E["Design & simplicity"]
    B --> F["Installed review skills"]
    C --> G["Validate & consolidate findings"]
    D --> G
    E --> G
    F --> G
    G --> H["One review report"]
```

1. Resolve the review target and its stated intent.
2. Load the selected lenses and identify which skills are available.
3. Dispatch one subagent per lens, in parallel, against the same target.
4. Verify reported blockers against the code, deduplicate overlapping findings, and explain any disagreements or coverage gaps.

The report includes a summary of the change, each lens's verdict and top finding, an overall verdict, and an evidence-checked must-fix list. Missing, substituted, and failed reviewers are surfaced rather than silently treated as passes.

## Review lenses

A lens is either a focus for a general-purpose reviewer or an installed skill, optionally steered by a focus. Mix and match as you like.

| Lens | What it looks for |
| --- | --- |
| Requirements | Does the implementation actually solve the stated problem? |
| Correctness | Bugs, edge cases, and regressions |
| Security | Applicable OWASP ASVS controls and concrete vulnerabilities |
| Simplicity | KISS, YAGNI, unnecessary abstractions |
| Design | SOLID principles and maintainability |
| Duplication | DRY violations with meaningful maintenance cost |
| Testing | Missing coverage of changed behavior |
| [Batman](https://github.com/smhimran/batman) | Evidence-based review, when its review skill is installed |
| Ponytail | Pragmatic simplification, when the relevant review skill is installed |

These are review perspectives, not a claim of formal compliance or guaranteed detection.

### Configure your own panel

Use `/legilimens setup`, or create one of these files manually:

- `~/.claude/review-lenses.md` — personal defaults across projects.
- `.claude/review-lenses.md` — project-specific configuration, which can be committed for the team.

One lens per bullet. Use a plain focus, an explicit skill name prefixed by `/`, or a skill followed by an em dash and a focus.

```markdown
- correctness and edge cases
- security, following OWASP ASVS
- YAGNI and KISS
- SOLID principles
- test coverage of the changed behaviour
- batman-review — evidence-based correctness and regressions
- /ponytail-review
```

The last two are optional examples; use the actual names of skills installed in your session. They are not bundled or required.

Configuration precedence (first available source wins; configurations are not merged):

1. Lenses explicitly named in your current invocation.
2. Project lens file.
3. Personal lens file.

An unavailable skill becomes a general-purpose focus lens when possible and is explicitly marked **substituted**. A failed reviewer is marked **failed**. Use fewer lenses for a quicker, narrower review; use more for broader coverage.

See [the example lens file](examples/review-lenses.md) for a dependency-free starter configuration.

## Example output

Illustrative output, not a benchmark or an actual review:

```text
What the change does
Adds an API endpoint for updating notification preferences.

Lenses
  Correctness       request-changes   Lost update on concurrent writes
  Security          request-changes   Missing ownership check
  Simplicity        approve
  SOLID             approve-with-nits
  Tests             request-changes   No unauthorized-user regression test

Verdict: request-changes

Must-fix
  src/preferences.py:42  Missing resource ownership check
    Raised by: Security, Tests
  src/preferences.py:67  Concurrent requests can overwrite preferences
    Raised by: Correctness
```

## Scope, cost and trust

- Reviews are intended to be report-only. Legilimens does not intentionally edit source files, post PR comments, or change branches. This is a prompt-level contract, not a security sandbox; use Claude Code permissions for enforcement.
- There is no Legilimens telemetry, hosted backend, or separate API key in this repository. Claude Code and any invoked third-party skill or integration operate under their own data handling and permissions.
- Each lens is a separate model task. Parallel execution may reduce elapsed time, but more lenses generally consume more tokens and usage quota.
- Only use trusted review skills and project configurations. Treat code and PR content as untrusted input; never grant extra permissions just to complete a review.
- AI review can miss issues or report false positives. An approval is not a substitute for human review, automated tests, or a formal security assessment.

## Contributing

Ideas for useful lenses, improvements to orchestration, and reproducible review failures are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Third-party skills and tools retain their own licenses.

Legilimens is an independent open-source project; it is not affiliated with Anthropic or the Harry Potter franchise.
