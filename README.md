# Legilimens

A Claude Code skill that reads a PR from every angle at once. It fans out one review subagent per **lens** you choose, then merges their findings into one report: what the change does, each lens's verdict, an overall verdict, and a deduplicated must-fix list.

A lens is either an installed skill (optionally steered by a focus) or a plain focus like "security" or "SOLID". You decide which skills review your code and what each one looks for.

## Install

```sh
git clone https://github.com/smhimran/legilimens.git ~/.claude/skills/legilimens
```

## Use

```
/legilimens setup          # pick your lenses from the review skills you have installed
/legilimens 123            # review PR #123
/legilimens main..feature  # review a range
/legilimens                # review the current branch
/legilimens just security and KISS on 123   # one-off lens choice
```

## Lens file

Lenses are read from the first of these that exists:

1. Lenses named in the invocation (that run only)
2. `.claude/review-lenses.md` in the repo under review (shared with your team)
3. `~/.claude/review-lenses.md` (personal)

One lens per line: `- <skill-name> — <focus>` or `- <focus>`.

```md
- code-review — correctness bugs
- security, following OWASP ASVS
- YAGNI and KISS
- SOLID principles
- test coverage of the changed behaviour
```

If a named skill isn't installed, that lens runs as a general reviewer with its focus and is marked **substituted** in the report.
