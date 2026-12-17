<div align="center">

# Legilimens

**Every diff has its secrets.**

Multi-agent, multi-perspective code review for your AI coding agent.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-5369d6)](https://agentskills.io/)

[Quick start](#quick-start) · [Review lenses](#review-lenses) · [How it works](#how-it-works) · [Contributing](CONTRIBUTING.md)

</div>

A single reviewer can miss things that another reviewer would catch. **Legilimens** brings your existing review skills and engineering principles together, runs them as separate subagents in parallel, and consolidates their findings into one review.

You choose the reviewers. Each gets its own lens. Legilimens brings their findings together.

## Quick start

Legilimens follows the open [Agent Skills](https://agentskills.io/) format. Full reviews require a coding agent with skill loading, independent subagents, and read access to the target. Git is required for local Git reviews; PR reviews also need access to the PR and diff (for example, authenticated GitHub CLI or a GitHub integration).

### Install

With Node.js/npm available, use the optional [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add smhimran/legilimens --skill legilimens
```

Select the agents and scope to install to. Add `-g` for user-wide installation. The installer has its own telemetry; see its [documentation](https://www.skills.sh/docs/cli) for opt-out options, or use Git directly:

**Claude Code**

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/smhimran/legilimens.git ~/.claude/skills/legilimens
```

**OpenAI Codex**

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/smhimran/legilimens.git ~/.agents/skills/legilimens
```

For project-only installation, use `.agents/skills/legilimens` from the project root for Codex, or `.claude/skills/legilimens` for Claude Code. Other hosts can use the skills CLI or clone into a supported skill directory. Avoid duplicate installations.

### Configure and review

Open your coding agent in the repository you want to review. Configure lenses, then request a review.

| Agent | Setup | Review example |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `/legilimens setup` | `/legilimens 123` |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `$legilimens setup` | `$legilimens review PR #123 using parallel subagents` |
| [Cursor / compatible releases](https://cursor.com/changelog/2-4) | Ask: Use Legilimens to configure my review lenses | Ask: Use Legilimens to review PR #123 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | Same natural-language request | Same natural-language request |
| [OpenCode](https://opencode.ai/docs/skills/) | Same natural-language request | Same natural-language request |
| [GitHub Copilot in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) | Same natural-language request | Same natural-language request |

Choose from installed review skills or suggested engineering lenses. No extra skills are required for plain-focus reviewers. Restart or reload the host if the skill is not discovered. In Codex, select the skill with the skills picker or type the dollar-sign skill mention.

**Compatibility:** these are documented installation and invocation paths, not a live-tested compatibility matrix. Full review requires native independent delegation. See the host documentation for [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), [Gemini subagents](https://geminicli.com/docs/core/subagents/), [OpenCode agents](https://opencode.ai/docs/agents/), and [VS Code subagents](https://code.visualstudio.com/docs/agents/run/subagents). Parallel dispatch, repeated child-agent calls, and access to additional skills inside children may vary by version and configuration. Start with plain-focus lenses. Installation alone does not enable missing agent capabilities.

Legilimens reports when it cannot delegate, rather than silently simulating independent reviewers in a single response. Independent reviews may run in batches if concurrency is limited.

### Usage

Examples use Claude Code syntax. In Codex replace `/legilimens` with `$legilimens`; elsewhere ask the agent to use the Legilimens skill with the equivalent target and lenses.

| Command | What it reviews |
| --- | --- |
| `/legilimens setup` | Configure lenses without starting a review |
| `/legilimens` | Current branch relative to the default branch, falling back to uncommitted changes if that diff is empty |
| `/legilimens 123` | Pull request #123 |
| `/legilimens https://github.com/owner/repo/pull/123` | A specific pull request |
| `/legilimens main..feature` | A Git revision range |
| `/legilimens just security and KISS on 123` | A one-off review with only those lenses |

### Update

For skills CLI installations, use `npx skills update`. For manual Git installations, pull in the directory you cloned:

```sh
# Claude Code
git -C ~/.claude/skills/legilimens pull --ff-only
# Codex
git -C ~/.agents/skills/legilimens pull --ff-only
```

Legilimens is a single Markdown skill, not a separate server or CLI.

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
3. Dispatch one independent subagent per lens against the same target, in parallel where supported.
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

Use the setup invocation for your agent, or create one of these host-independent files manually:

- `~/.agents/review-lenses.md` — personal defaults across projects.
- `.agents/review-lenses.md` — project-specific configuration, which can be committed for the team.

Existing `.claude/review-lenses.md` and `~/.claude/review-lenses.md` files remain supported as fallbacks at the same scope. These are Legilimens configuration files, not native agent configuration. No migration is required.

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
2. Project `.agents/review-lenses.md`.
3. Project `.claude/review-lenses.md` (legacy).
4. Personal `~/.agents/review-lenses.md`.
5. Personal `~/.claude/review-lenses.md` (legacy).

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

- Reviews are intended to be report-only. Legilimens does not intentionally edit source files, post PR comments, or change branches. This is a prompt-level contract, not a security sandbox; use your host's sandbox and permissions for enforcement.
- There is no Legilimens telemetry, hosted backend, or separate API key in this repository. Your coding agent and any invoked third-party skill, installer, or integration operate under their own data handling and permissions.
- Each lens is a separate model task. Parallel execution may reduce elapsed time, but more lenses generally consume more tokens and usage quota.
- Only use trusted review skills and project configurations. Treat code and PR content as untrusted input; never grant extra permissions just to complete a review.
- AI review can miss issues or report false positives. An approval is not a substitute for human review, automated tests, or a formal security assessment.

## Contributing

Ideas for useful lenses, improvements to orchestration, and reproducible review failures are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Third-party skills and tools retain their own licenses.

Legilimens is an independent open-source project; it is not affiliated with any coding agent vendor or the Harry Potter franchise.
