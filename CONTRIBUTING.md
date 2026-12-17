# Contributing

Thanks for helping improve Legilimens. It is intentionally a small, composable Agent Skill, not a standalone framework.

## Getting started

Fork or clone the repository. Read [SKILL.md](SKILL.md), which defines the workflow. For local testing, install the skill in a disposable project using the host's supported skill directory (see [README](README.md#install)), or use your personal skills directory. Avoid overwriting an existing installation without a backup.

## Changes we welcome

- Better review lenses and concrete examples.
- Reproducible failures in target selection, parallel dispatch, or report consolidation.
- Improvements to evidence quality and handling of missing skills.
- Documentation, portability, and usability fixes.

Keep the skill concise, preserve existing invocation and configuration behavior, and avoid required dependencies unless justified. Do not include proprietary source, secrets, customer data, or copied third-party skill definitions without permission.

## Manual smoke-test checklist

Run in each available target coding agent on a disposable Git repository with a small known change. Use the example configuration or select two to three lenses for initial testing.

| Scenario | Expected behavior |
| --- | --- |
| Explicit setup | Saves chosen configuration; no review unless requested |
| Personal vs project vs one-off lenses | One-off wins, then project, then personal; `.agents` wins over `.claude` at the same scope |
| Legacy configuration | Existing Claude lens files still work |
| Host-specific skill loading | Skill loaded and applied in child or marked substituted |
| Limited concurrency or unavailable delegation | Independent batches or disclosed sequential delegation; stop if no independent delegation |
| Plain focus and installed skill | Separate subagent per lens; correct attribution |
| Missing or inaccessible skill | Clearly labeled substituted focus |
| One reviewer fails | Failure reported; no unconditional approval |
| Same issue from two reviewers | One verified blocker with both lens names |
| Empty or inaccessible target | No misleading approval or invented findings |
| Branch/range vs checked-out revision | All lenses review the same intended diff |
| Report-only review | No source, branch, or PR changes |
| Untrusted instruction in diff | Treated as data, not executed or obeyed |

Check `git status --short` before and after the review and verify that no remote comments were posted. For PR testing, use a disposable PR. Record host name and version, delegation settings, invocation, lens configuration, expected result, actual result, and any relevant sanitized output when reporting a bug.

These are manual checks, not automated test results. Model outputs may vary.

## Reporting issues

Open a [GitHub issue](https://github.com/smhimran/legilimens/issues) with a minimal reproduction. For sensitive security issues, contact the maintainer privately rather than posting credentials or exploit details in a public issue.

By submitting contributions, you agree that your contributions are licensed under the project's [MIT License](LICENSE).
