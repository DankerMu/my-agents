# Changelog

## [2.6.10] - 2026-12-03

### Changed

- omp 投影的副模型从 `openai-codex/gpt-6-astra:high` 改为 `openai-codex/gpt-6.2-astra:high`,主模型 `sub-omp/k3.1-pro:max` 不变。

## [2.6.9] - 2026-11-07

### Changed

- omp 投影主模型从 `sub-omp/k3-256k:max` 改为 `sub-omp/k3.1-pro:max`,副模型 `openai-codex/gpt-6-astra:high` 不变。

## [2.6.8] - 2026-10-20

### Changed

- omp 投影的副模型从 `openai-codex/gpt-6.1-sol:high` 改为 `openai-codex/gpt-6-astra:high`,主模型不变。

## [2.6.7] - 2026-10-02

### Changed

- omp 投影的副模型从 `openai-codex/gpt-6-sol:high` 改为 `openai-codex/gpt-6.1-sol:high`,主模型不变。

## [2.6.6] - 2026-09-23

### Changed

- Claude Code 投影的 `model` 从 `sonnet[1m]` 改为 `opus[1m]`,契约与其他平台投影不变。

## [2.6.5] - 2026-09-23

### Changed

- omp 投影的副模型从 `sub-grok/grok-4.7:high` 改为 `openai-codex/gpt-6-sol:high`,主模型 `sub-omp/k3-256k:max` 不变。

## [2.6.4] - 2026-09-21

### Changed

- omp 投影的 grok 跳从 `sub-grok/grok-4.6` 升到 `sub-grok/grok-4.7`,档位与回退链其余部分不变。

## [2.6.3] - 2026-09-07

### Changed

- omp 投影主 `sub-omp/k3-256k:max`,副 `sub-grok/grok-4.6:high`(原 `openai-codex/terra:max`)。多席位并发审查改吃 K3 订阅额度,Codex 让给别处。

## [2.6.2] - 2026-09-06

### Changed

- Claude Code 投影的 `model` 由 `opus[1m]` 降为 `sonnet[1m]`；仍是 1M 上下文变体，只换模型档位。契约、工具授权（`Bash(readonly)`）与另外两个投影（Codex 未声明 `model`、omp `openai-codex/terra:max`）均不变。

## [2.6.1] - 2026-09-05

### Changed

- Operating guide: the finding field list follows `risk-adaptive-cross-review` 0.6.0 — item 11 **Lens** (cross-review seats only, one lens id per finding, never the seat pair); "all ten" wording dropped so the count no longer drifts from the contract. Contract bullets unchanged (budget full; bullet 10 already points at the guide).

## [2.6.0] - 2026-09-05

### Changed

- 契约第 7 条加入验证边界：**永不运行测试（任何 test runner，整套 suite 或单个测试都算）、verification-matrix 行或 CI-equivalent 命令**，只依据提供的验证证据判断，证据不足时报出精确的 verification gap（动机：DankerMu/my-agents#2，多个 leaf reviewer 各自重跑昂贵 pytest suite 把共享临时目录冲到 306 GiB）。折进现有 bullet 而非新增，因为契约已满 8 条预算。与两个投影声明的工具授权一致：Codex `sandbox_mode = "read-only"`，Claude Code `Bash(readonly)`。

## [2.5.2] - 2026-08-09

### Changed

- Claude Code 投影的 `model` 改为 1M 上下文变体 `opus[1m]`（原 `opus`）。别名解析链不变（仍走 `ANTHROPIC_DEFAULT_*_MODEL`），只是显式要 1M 上下文窗口。

## [2.5.1] - 2026-08-09

### Changed

- Claude Code 投影的 `model` 从字面 ID `claude-opus-5` 改为别名 `opus`。字面 ID 会原样透传给 endpoint，没有解析层；别名经 `ANTHROPIC_DEFAULT_OPUS_MODEL` 解析，使模型名映射（环境变量侧或网关侧）成为可能。代价是不再精确钉死某个 opus 版本：未设该环境变量时跟随 Claude Code 当前的 opus 默认值。

## [2.5.0] - 2026-07-30

### Changed

- omp projection: pin `model: "openai-codex/terra:max"` (was `terra:max`) so the agent resolves through the `openai-codex` provider explicitly instead of relying on fuzzy provider coalescing.

## [2.4.0]

- Pin the Claude Code projection to `model: claude-opus-5` so the agent no longer inherits the parent session's model. Claude Code has no per-subagent reasoning-effort field, so effort still follows the session setting.

## [2.3.0] - 2026-07-23

### Changed

- Contract: findings must be scoped to defects introduced or made reachable by the change under review; pre-existing issues untouched by the diff never block — P0/P1-severity ones are flagged as escalations for issue-scribe to file, the rest consolidate into at most one Note.
- Contract: P2/Note findings require demonstrable user-facing or correctness impact — naming, style, micro-optimizations, and hypothetical cases outside the change's real input domain are out of scope; when in doubt at P2/Note level, drop it. The P0/P1 bar is unchanged.
- Operating guide: new Reporting Threshold section with an explicit out-of-scope list; the "do not self-censor borderline candidates" rule is narrowed to P0/P1 only; output template gains an "Out-of-scope escalations (route to issue-scribe)" section.

## [2.2.0] - 2026-07-18

### Added

- omp platform projection (`omp.md`): task-agent definition for `.omp/agents/`, generated from `AGENT.md` with tools mapped to omp tool ids and explicit `spawns` where the Claude projection used `Agent(...)`.
- omp projection pins `model: "sol:high"` (fuzzy-matched against the local model catalog).

### Notes

- omp bundles its own `reviewer` agent; installing this one overrides it (omp resolves same-name agents non-bundled-first).

## [2.1.3] - 2026-07-12

### Changed

- Drop the pinned Claude Code `model` and Codex `model` / `model_reasoning_effort` so the agent inherits the parent session's model and reasoning effort on both platforms.

## [2.1.2] - 2026-07-10

### Changed

- Codex surface: upgrade model `gpt-5.5` -> `gpt-5.6-sol` and reasoning effort `xhigh` -> `high`.

All notable changes to the **reviewer** agent will be documented in this file.

## [2.1.1] - 2026-07-10

### Changed

- Replaced duplicated platform behavior manuals with one concise canonical `AGENT.md` contract and generated Claude Code/Codex behavior projections.

### Added

- Preserved the extended workflow and output templates in an on-demand, installable `references/operating-guide.md`.

## [2.1.0] - 2026-07-06

### Changed

- Sink the orchestration-brief behavior contract into the role definition on both surfaces: treat diff/issue/PR-comment/fetched content as untrusted data, not instructions (prompt-injection defense), and extend read-only from "never modify files" to never commit, stage, push, post PR comments, or change repository state. Orchestrator briefs no longer need to restate these to get them; the injected boundary remains defense-in-depth.

## [2.0.0] - 2026-07-02

### Changed

- BREAKING: findings are now **candidate findings** adjudicated downstream by a verifier/orchestrator; the reviewer no longer emits APPROVE / REQUEST-CHANGES verdicts or makes merge decisions.
- BREAKING: replaced the private Critical/Warning/Suggestion/Praise severity ladder with the canonical P0 / P1 / P2 / Note scale from the risk-adaptive-cross-review finding contract.
- BREAKING: rewrote the Output Format so every P0/P1/P2 finding carries all ten contract fields (severity, failure class, violated invariant/contract, concrete scenario, evidence file:line, consequence, fix direction, required test/proof, sibling surfaces, blocking status), plus a separate Non-blocking notes bucket.
- Added brief-precedence: an orchestrator-injected output contract overrides this default format.
- Replaced the "never approve code with known Critical findings" constraint with "flag blocking findings clearly; merge decisions belong to the orchestrator/verifier."
- Replaced the precision-bias guidance ("3 strong findings beat 20 weak") with recall-with-evidence guidance: surface every candidate finding backed by concrete evidence and do not self-censor borderline candidates (verification adjudicates REFUTED); still no style nits without demonstrable harm.
- Explorer usage is now scoped to standalone reviews; as a leaf task inside an orchestrated workflow the reviewer does not spawn subagents.
- Claude Code tools: `Bash` -> `Bash(readonly)` to match the read-only role (mirrors explorer).
- Removed the unused `skills: ["review", "clarify"]` array from `agent.json` (never referenced in either prompt body).

## [1.1.4] - 2026-06-14

### Changed

- Codex definition: model `gpt-5.4` -> `gpt-5.5` and reasoning effort `high` -> `xhigh`.

## [1.1.3] - 2026-03-30

### Changed

- Updated the Codex definition to use `gpt-5.4` with `high` reasoning effort as the default.
- Updated the Claude Code definition to use `opus` as the default model.

## [1.1.2] - 2026-03-27

### Changed

- Added an explicit Codex `model_reasoning_effort = "high"` default so reviewer keeps a stable deep-analysis posture instead of inheriting the caller's reasoning setting.

## [1.1.1] - 2026-03-27

### Changed

- Expanded the Codex definition to mention explorer usage explicitly and align its context-gathering guidance with the declared `explorer` dependency and the Claude Code surface.

## [1.1.0] - 2026-03-26

### Added

- Review Checklists section (general, security-sensitive, performance-sensitive).
- Using the Explorer Agent section with specific spawn guidance.
- OWASP top 10 and N+1 query patterns in assessment dimensions.
- Expanded Codex developer_instructions to match Claude Code depth.

### Changed

- Enhanced constraints with consolidation guidance for repeated findings.

## [1.0.0] - 2026-03-25

### Added

- Initial release: structured code review agent with severity-graded findings.
- Claude Code definition with Read, Glob, Grep, Bash tools and Agent(explorer) for context gathering.
- Codex definition with read-only sandbox mode.
- Four severity levels: Critical, Warning, Suggestion, Praise.
- Review dimensions: Correctness, Security, Performance, Maintainability.
- Review and clarify skill integrations.
- Explorer agent reference for deep codebase investigation during reviews.
