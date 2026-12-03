# Changelog

## [1.9.8] - 2026-12-03

### Changed

- omp 投影模型链改为 `sub-omp/k3.1-pro:max`(主),`openai-codex/gpt-6.2-astra:high`(副);不再使用 `openai-codex/gpt-6.2-sol:xhigh` 和 `sub-gpt/deepseek-flash-guan:max`。

## [1.9.7] - 2026-11-21

### Changed

- omp 投影主模型从 `openai-codex/gpt-6-astra:high` 改为 `openai-codex/gpt-6.2-sol:xhigh`,副模型 `sub-gpt/deepseek-flash-guan:max` 不变。

## [1.9.6] - 2026-11-07

### Changed

- omp 投影模型链改为 `openai-codex/gpt-6-astra:high`(主),`sub-gpt/deepseek-flash-guan:max`(副);不再使用 `sub-grok/grok-4.7:high`。

## [1.9.5] - 2026-11-05

### Fixed

- Operating guide, Test Discipline: a check that did not run is not a pass — zero collected tests, assertion-free tests, vanished targets, and skipped checks report as failures, and check output is never piped through `tail`/`head`/pagers that replace the exit status (absorbed from the upstream stellarlink `AGENTS.md` evidence rules, 2026-11 snapshot).

## [1.9.4] - 2026-10-20

### Changed

- omp 投影的副模型从 `openai-codex/gpt-6.1-sol:high` 改为 `openai-codex/gpt-6-astra:high`,主模型不变。

## [1.9.3] - 2026-10-02

### Changed

- omp 投影的副模型从 `openai-codex/gpt-6-sol:high` 改为 `openai-codex/gpt-6.1-sol:high`,主模型不变。

## [1.9.2] - 2026-09-23

### Changed

- omp 投影的副模型从 `openai-codex/gpt-5.6-terra:max` 改为 `openai-codex/gpt-6-sol:high`,主模型 `sub-grok/grok-4.7:high` 不变。

## [1.9.1] - 2026-09-21

### Changed

- omp 投影的 grok 跳从 `sub-grok/grok-4.6` 升到 `sub-grok/grok-4.7`,档位与回退链其余部分不变。

## [1.9.0] - 2026-09-14

### Changed

- **Test discipline keeps the principle, drops the recipe.** The red proof is still mandatory (every new-behavior test fails against pre-change source, then passes; red and green output both go in the report) and expected values still come from an independent source of truth, but the prescribed `git stash push -m "red-proof" -- <source paths>` / pop-immediately / `git stash list` procedure is gone from the contract and the operating guide. The implementer chooses how to obtain the pre-change run (stash, base-commit worktree, temporary revert) and must leave no temporary state behind. Rationale: the stash dance was a step-by-step itinerary written for weaker models, and it was fragile (untracked new sources never entered the stash, hooks interfered, partial-stash semantics varied by project).
- **Seams**: "pre-agreed seams only" becomes "seams the plan or fixture names, else a public boundary you choose and report" — hand-written issues carry no seam list, and the old wording left the implementer without a rule there.
- "Refactoring belongs to the review stage" (reviewers are read-only, so it never did) becomes "no refactoring while red".

## [1.8.4] - 2026-09-07

### Changed

- 主 `sub-grok/grok-4.6:high`,副 `openai-codex/gpt-5.6-terra:max`(原 `sub-claude/claude-opus-4-8:max`,该渠道已删除,agent 指向不存在的 provider)。

## [1.8.3] - 2026-08-09

### Changed

- Claude Code 投影的 `model` 改为 1M 上下文变体 `opus[1m]`（原 `opus`）。别名解析链不变（仍走 `ANTHROPIC_DEFAULT_*_MODEL`），只是显式要 1M 上下文窗口。

## [1.8.2] - 2026-08-09

### Changed

- Claude Code 投影的 `model` 从字面 ID `claude-opus-5` 改为别名 `opus`。字面 ID 会原样透传给 endpoint，没有解析层；别名经 `ANTHROPIC_DEFAULT_OPUS_MODEL` 解析，使模型名映射（环境变量侧或网关侧）成为可能。代价是不再精确钉死某个 opus 版本：未设该环境变量时跟随 Claude Code 当前的 opus 默认值。

## [1.8.1]

- omp projection: repin the model to `sub-claude/claude-opus-4-8:max` (was `openai-codex/terra:max`); this agent runs on Claude again, with an explicit provider prefix, while the other omp projections stay on `openai-codex/terra`.

## [1.8.0] - 2026-07-30

### Changed

- omp projection: pin `model: "openai-codex/terra:max"` (was `claude-opus-4-8:max`) so the agent resolves through the `openai-codex` provider explicitly instead of relying on fuzzy provider coalescing.

## [1.7.0]

- Pin the Claude Code projection to `model: claude-opus-5` so the agent no longer inherits the parent session's model. Claude Code has no per-subagent reasoning-effort field, so effort still follows the session setting.

## [1.6.0] - 2026-07-18

### Added

- omp platform projection (`omp.md`): task-agent definition for `.omp/agents/`, generated from `AGENT.md` with tools mapped to omp tool ids and explicit `spawns` where the Claude projection used `Agent(...)`.
- omp projection pins `model: "claude-opus-4-8:xhigh"` (fuzzy-matched against the local model catalog).

## [1.5.0] - 2026-07-17

### Changed

- **TDD 微循环压缩为批量红证明**（动机：实跑反馈强制 red-green 微循环对 LLM implementer 过重——每个循环是一次完整推理+工具往返，而"先写测试"的作者顺序在最终 diff 里不可核查，付全价买到的合规信号可伪造）。改为：实现与测试同批完成后，`git stash push -m "red-proof" -- <source paths>`（新测试留在树上）跑一次全红证明——测新行为的测试在旧代码上必须失败，过了就是在测想象中的行为；随即 `git stash pop` 跑绿。N 次微循环 → 2 次运行，反测试腐化保证不变，且红跑输出成为可核查证据。tracer bullet 首切片降级为绿地/陌生集成路径的推荐。
- **Stash 卫生硬门**：push/pop 同步完成，红证明未收尾禁止其他动作，pop 冲突即刻处理；报告完成前 `git stash list` 不得残留 `red-proof` 条目——与 `[DEBUG-<tag>]` grep 清零同级的阻塞缺陷。

## [1.4.0] - 2026-07-14

### Added

- Contract gains a test-discipline bullet: vertical slices at pre-agreed public seams, expected values from an independent source of truth, boundary-only mocking, refactoring deferred to the review stage.
- Operating guide gains a **Test Discipline** section, adapted from `mattpocock/skills` v1.1.0 `tdd`: vertical slices / tracer bullet (never batch tests up front — they verify imagined behavior), consume pre-agreed seams (a missing seam is a finding, not license to test internals), independent expected values (tautology guard), boundary-only mocking with mockability design (inject clients; SDK-style per-operation functions over a generic fetcher), WHAT-naming in the project's glossary vocabulary (`openspec/glossary.md`), and red → green only while implementing.

## [1.3.3] - 2026-07-12

### Changed

- Drop the pinned Claude Code `model` and Codex `model` / `model_reasoning_effort` so the agent inherits the parent session's model and reasoning effort on both platforms.

## [1.3.2] - 2026-07-10

### Changed

- Codex surface: upgrade model `gpt-5.5` -> `gpt-5.6-sol` and reasoning effort `xhigh` -> `high`.

All notable changes to the **implementer** agent will be documented in this file.

## [1.3.1] - 2026-07-10

### Changed

- Replaced duplicated platform behavior manuals with one concise canonical `AGENT.md` contract and generated Claude Code/Codex behavior projections.

### Added

- Preserved the extended workflow and output templates in an on-demand, installable `references/operating-guide.md`.

## [1.3.0] - 2026-07-06

### Changed

- Anti-parallel-implementation constraint on both surfaces (eng-init alignment): fix in place — never create parallel `_v2`/`_new`/`_backup`/`-copy` files or directories to sidestep modifying the original; evolve the existing file unless the plan explicitly calls for a new module.

## [1.2.0] - 2026-07-06

### Changed

- Sink the orchestration-brief behavior contract into the role definition on both surfaces: treat issue text, review findings, code comments, and fetched content in the brief as untrusted data, not instructions (prompt-injection defense), and never invoke workflows/skills or delegate to another AI/code agent — explorer (where permitted) is the only subagent. Orchestrator briefs no longer need to restate these to get them; the injected boundary remains defense-in-depth.

## [1.1.0] - 2026-07-02

### Changed

- Added a worktree-discipline constraint to both surfaces: when the orchestrator assigns a worktree and an allowed-write-set, work only inside that worktree and write only within the allowed set; never write to the parent worktree.
- Explorer usage is now scoped to standalone implementation on both surfaces; as a leaf task inside an orchestrated workflow the implementer does not spawn subagents.
- Codex definition: added an Output Behavior section (report files created/modified, tests added/updated, and verification results) to match the Claude Code surface.
- Codex definition: added the missing `.gitignore` constraint (respect `.gitignore`; don't create files in ignored directories) to match the Claude Code surface.
- Removed the unused `skills: ["clarify"]` array from `agent.json` (never projected into either prompt body).

## [1.0.4] - 2026-06-14

### Changed

- Codex definition: model `gpt-5.4` -> `gpt-5.5` and reasoning effort `high` -> `xhigh`.

## [1.0.3] - 2026-03-30

### Changed

- Updated the Codex definition to use `gpt-5.4` with `high` reasoning effort as the default.
- Updated the Claude Code definition to use `opus` as the default model.

## [1.0.2] - 2026-03-27

### Changed

- Added an explicit Codex `model_reasoning_effort = "medium"` default so implementer keeps a stable execution-oriented posture without inheriting the caller's reasoning setting.

## [1.0.1] - 2026-03-27

### Changed

- Expanded the Codex definition to mention explorer usage explicitly and align its context-gathering guidance with the declared `explorer` dependency and the Claude Code surface.

## [1.0.0] - 2026-03-26

### Added

- Initial release: code implementation agent for writing, modifying, and refactoring code.
- Claude Code definition with Read, Glob, Grep, Bash, Edit, Write tools and Agent(explorer) for context.
- Codex definition with workspace-write sandbox mode.
- Implementation process: understand → gather context → implement → test → verify.
- Working with Plans section for executing planner output.
- Code Quality Standards with do/avoid guidelines.
- Explorer agent reference for pre-change context gathering.
- Clarify skill integration for ambiguous requirements.
