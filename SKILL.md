---
name: legilimens
description: Fan out parallel reviews of a PR, branch, or diff, one subagent per review lens the user configured (an installed skill, a plain focus such as security or SOLID, or both). Use when the user asks for a fan-out or multi-lens review. Pass `setup` to choose lenses.
---

# Legilimens: fan-out code review

A **lens** is one reviewer: an installed skill, a plain focus, or a skill steered by a focus. Lenses live in a lens file, so each person or team picks which skills review their code and what each one looks for.

## 1. Load the lenses

Use the first source that exists:

1. Lenses named in the invocation ("just security and KISS"), for this run only.
2. `.claude/review-lenses.md` in the repo under review: team lenses.
3. `~/.claude/review-lenses.md`: personal lenses.

If none exists, or the invocation says `setup`, run **Setup** below, then continue.

Lens file format, one lens per `- ` line:

- `- <skill-name> — <focus>`: the subagent invokes that skill, steered by the focus. A leading `/` on the name is fine.
- `- <focus>`: a general-purpose subagent reviews with that focus.

Check every skill name against the skills available in this session. A skill that is missing or cannot be invoked becomes a plain-focus lens (its focus text, or the skill name when there is none) and is marked **substituted** in the report.

Done when every lens resolves to a skill or a focus, with substitutions noted.

## 2. Pin the target

Resolve what was mentioned to one concrete target all lenses review: a PR number or URL, a `base..head` range, or the working-tree diff. With nothing mentioned, use the current branch against its merge base with the default branch; if that is empty, the uncommitted diff. Capture the stated intent too (PR description, linked ticket), so lenses can check the change against it.

## 3. Fan out

Dispatch one subagent per lens in a single message so they run in parallel. Each prompt carries the target, the stated intent, the lens, and this contract:

- Report-only: the subagent returns findings and leaves files, PR comments, and branches untouched.
- Findings most severe first, each with `file:line`, severity (blocker / should-fix / nit), and the concrete failure it causes.
- A verdict: approve, approve-with-nits, or request-changes.

For a skill lens, the prompt says: invoke the `<skill>` skill with the Skill tool on this target, focusing on `<focus>`.

Done when every lens has returned, or is recorded as failed with its reason.

## 4. Report

1. **What the change does**: a few plain sentences on the behaviour change and the problem it solves.
2. **Lenses**: one line per lens with its verdict and top finding. Mark substituted and failed lenses.
3. **Verdict**: the worst lens verdict, unless you overrule a lens whose blocker does not hold; say why.
4. **Must-fix**: blockers deduplicated across lenses, each with `file:line` and the lenses that raised it. Check each against the code before listing it; drop the ones that don't hold and say so.

## Setup

1. From the skills available in this session, list the ones whose description is about reviewing or auditing code. Show them numbered beside these starter focus lenses: requirements (does it do what it claims?), correctness bugs, security (OWASP ASVS), simplicity (YAGNI, KISS), SOLID, DRY, test coverage.
2. Ask which to use and, for each chosen skill, what it should focus on. The user can add focus lenses of their own. "Defaults" means the starter focus lenses.
3. Ask where to save: personal (`~/.claude/review-lenses.md`) or this repo (`.claude/review-lenses.md`, shared with the team). Write the file in the lens format.

Done when the lens file exists and the user has seen its contents.
