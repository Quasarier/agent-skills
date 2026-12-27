# Quasarier Agent Skills

[![Tests](https://github.com/Quasarier/agent-skills/actions/workflows/test.yml/badge.svg)](https://github.com/Quasarier/agent-skills/actions/workflows/test.yml)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-275D51)
![Codex](https://img.shields.io/badge/Codex-demo_passed-267054)
![Copilot](https://img.shields.io/badge/Copilot_CLI-demo_passed-267054)
![OpenCode](https://img.shields.io/badge/OpenCode-demo_passed-267054)
![MIT](https://img.shields.io/badge/license-MIT-5A4678)

Six Agent Skills for CSV reconciliation, SQL metric debugging, README testing, TypeScript dependency upgrades, Python bug reproduction and meeting decision logs. Every skill includes a working example, local scripts and tests. Open a skill below for its demo commands.

| Skill | Runtime | Try asking | Sample finding |
| --- | --- | --- | --- |
| [csv-reconcile](skills/csv-reconcile) | Python 3.10+ | Compare shop and warehouse exports by id and explain why the totals agree. | Order 001 gains 5 and 002 loses 5. |
| [quickstart-check](skills/quickstart-check) | Node.js 22+ and npm | Replay the trusted missing-build example and identify the first failing line. | Line 6 runs npm start before dist.js exists. |
| [upgrade-impact](skills/upgrade-impact) | Node.js 22+ and npm | Trace the removed demo-sdk export through the sample client. | Four calls reference send, including a renamed call. |
| [metric-drift](skills/metric-drift) | Python 3.11+ | Explain the revenue gap in the paid and mixed queries. | Order 001 adds 800 cents and 002 adds 450. |
| [issue-to-repro](skills/issue-to-repro) | Python 3.11+ | Minimize the trusted cart reproduction and check both versions. | Only --subtotal 50 is needed to reproduce the wrong fee. |
| [decision-trace](skills/decision-trace) | Python 3.11+ | Which decision was disputed on April 8? | D2 has conflicting export retention periods of 7 and 30 days. |

## Install

Run this from a project root with Git, Node.js 22+ and npm. It copies all six skills into the project. Remove agent names you do not use. Review existing same-name folders before updating.

```sh
npx --yes skills@1.12.2 add Quasarier/agent-skills --skill '*' --agent codex claude-code github-copilot opencode --copy -y
```

For manual installation, copy each desired folder under skills/ into the parent directory below. Start a new session in the project.

| Agent | Project directory | How to use |
| --- | --- | --- |
| Codex | `.agents/skills/` | Type `$` and choose the skill. |
| Claude Code | `.claude/skills/` | Enter `/skill-name` followed by the task. |
| GitHub Copilot CLI | `.agents/skills/` | Check `copilot skill list` and request the skill by name. |
| OpenCode | `.agents/skills/` | Ask the agent to load the skill by name. |

For the upgrade scanner, run `npm ci --ignore-scripts` inside its installed folder once. The agent instructions include this step.


## Compatibility

Each agent received six requests naming the installed skills. For a pass, the agent had to read or load the instructions, invoke the real helper on the project fixtures, and return the expected finding. The Windows runs used Python 3.12 and Node.js 24. The tests cover explicit invocation. Automatic routing from an unnamed task is a separate check.

| Demo | Codex CLI 0.180.0 | Copilot CLI 1.0.91 | OpenCode 2.2.5 | Claude Code |
| --- | --- | --- | --- | --- |
| CSV offsets | Pass | Pass | Pass | Pending |
| Broken and corrected README | Pass | Pass | Pass | Pending |
| TypeScript call aliases | Pass | Pass | Pass | Pending |
| SQL contribution deltas | Pass | Pass | Pass | Pending |
| Reduced cart reproduction | Pass | Pass | Pass | Pending |
| April 8 decision snapshot | Pass | Pass | Pass | Pending |

Claude Code installation was checked. Runtime verification requires a signed-in session. OpenCode used its free DeepSeek Flash model. For Codex CLI on Windows, the standalone npm CLI with workspace-write and automatic approval review completed the demos. Copilot CLI required permission to run the Python and Node helpers.

### Reproduce the checks

Install the skills above in a fresh project. Install the upgrade scanner dependency and build sample.db from the metric-drift fixtures. Run the demo prompts in the table at the top, explicitly naming each skill. Use the bundled examples and authorize project execution only for the trusted samples.

- CSV totals both equal 60. The changes for 001 and 002 cancel.
- The missing-build quickstart fails on line 6. Replaying fixed.md prints Demo ready.
- The removed send export has four calls. The scanner reports their exact local spellings as deliver, post, send and sdk.send. All three agents repeated this check after the alias fix.
- The two SQL deltas are +800 and +450 cents.
- The cart case reduces to --subtotal 50 and prints 55.
- The April 8 snapshot disputes D2 because seven days conflicts with the approved 30 days.

The skill-specific runtimes in the table apply to manual installs too. Python helpers use the standard library. The TypeScript scanner uses a pinned npm dependency. Quickstart replay and bug reproduction execute code with your permissions only when explicitly enabled. Use trusted samples or an isolated environment.

## Standalone repositories

Each skill also has its own release history. This collection contains a snapshot of each package.

[csv-reconcile](https://github.com/Quasarier/csv-reconcile) · [quickstart-check](https://github.com/Quasarier/quickstart-check) · [upgrade-impact](https://github.com/Quasarier/upgrade-impact) · [metric-drift](https://github.com/Quasarier/metric-drift) · [issue-to-repro](https://github.com/Quasarier/issue-to-repro) · [decision-trace](https://github.com/Quasarier/decision-trace)

## License

MIT. Maintained by [Quasarier](https://github.com/Quasarier).

