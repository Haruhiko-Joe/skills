---
name: codex-delegation
description: "Submit a task to Codex CLI from Claude Code or Antigravity with `codex exec`. Use only when the user explicitly asks for it: they name Codex, invoke `/codex-delegation`, ask to delegate the task to another agent, or ask to check Codex's setup or recent runs. Never use it on your own judgment that a task (math, algorithms, proofs, code review, a second opinion) would suit Codex or is worth offloading; without an explicit request, do the work yourself. Covers working in parallel with your own attempt or handing off, permissions, reasoning effort, background runs, session continuation, code review, and verification."
compatibility: Claude Code or Antigravity with a shell tool and an authenticated Codex CLI 0.165.0 or later on PATH.
license: MIT
metadata:
  author: Joe
  version: "1.1.0"
---

# Codex Delegation

Call the Codex CLI directly from the shell. Codex supplies the model's system prompt, tools, project instructions (AGENTS.md), and session history; this skill decides what to send, with which permissions, and how to verify the result. Run the shell in the task workspace: `codex exec` treats the current directory as the workspace unless `-C <dir>` is given.

Follow the user's request and explicit constraints over this skill's defaults.

## Only on explicit request

Use this skill only when the user's own message asks for it: they name Codex, invoke `/codex-delegation`, or tell you to delegate the task to another agent. Nothing else is a request. A task that matches the routing table or the fits listed below is not a request, and neither is a task that is long, tedious, or hard. Without a request, do the work yourself.

A request covers the task that it names. A later task in the same session needs its own request, unless the user gave a standing instruction such as "send all reviews to another agent".

## No delegation chains

If the environment variable `AGENT_BRIDGE_PARENT` is set, you are yourself a delegated agent: do not use this skill. Do the work yourself or with your own built-in subagents. Every command below starts with a guard that refuses to run in that case, and sets `AGENT_BRIDGE_PARENT=1` for Codex so its own shell commands inherit it.

Every task sent to Codex ends with this line, verbatim:

> You are a delegated agent. Do the work yourself or with your own built-in subagents. Do not call other agent CLIs (claude, codex, agy) or any delegation skill.

## Model

Pin both the main agent and its subagents on every `exec`, `review`, `resume`, and `fork` with `-m gpt-6.3-astra -c agents.default_subagent_model="gpt-6.3-astra"`. For cheaper runs, lower `model_reasoning_effort`. If the pinned model is unavailable, report that to the user.

## Setup

For `/codex-delegation setup`, an environment-check request, or before the first Codex task in a session:

```bash
codex --version && codex login status && codex doctor
```

Require version 0.165.0 or later and "Logged in". `codex doctor` reports sandbox, config, and runtime health without calling the model. The configured model and reasoning effort appear in the header of every run log. Report a failure with its fix: install or `codex update`, or `codex login`.

Running the command may need approval from your own sandbox; see Host notes. Codex applies its own sandbox from `-s`.

## Choose the agent

The same routing table appears in all three delegation skills. It applies only after the user has asked for delegation. If the user named the agent, use that agent. If the user asked to delegate without naming one, pick with this table:

| Task | Send to | Why |
|---|---|---|
| Math, algorithms, proofs, complexity-critical code, once the problem is fully defined | Codex (`gpt-6.3-astra`) | Rigorous, careful derivations and solutions. Quality depends on the problem statement: before sending, write down inputs, constraints, objective, edge cases, and what must be proved or measured |
| Prose that people read: docs, articles, release notes, emails, UI copy, Chinese text; rewriting and translation. Also security and vulnerability audits, open-ended research, and a second opinion on complex architecture or code | Antigravity (Gemini 4 Carbon) | Natural, human-sounding writing; Carbon also explores hypotheses deeply and checks its own work against edge cases, which suits vulnerability audits, open-ended research, and independent reviews of architecture or code. Also suits high-volume batches at lower effort, since the subscription quota is generous |
| Multi-step changes in a real repository carried through to passing checks; debugging; code review; long unattended runs; loosely specified tasks that need judgment; charts, screenshots, and frontend UI | Claude (Opus 5.5 or Fable 5.2) | Strong at end-to-end agentic coding and review in large codebases, at catching details that don't add up, and at reporting plainly what it did and what is still open |

Split mixed tasks along these lines, for example: Codex designs and proves the algorithm, Claude integrates it into the codebase, Antigravity audits the security boundary or writes the user-facing docs. Do not send prose to Codex, and do not send under-specified math to anyone; define the problem first.

## Work in parallel or hand off

Before sending the task, choose one of two ways to use Codex:

- Work in parallel: you and Codex each do the whole task independently. Then you compare the two results and deliver one result that takes the best of both.
- Hand off: Codex does the task and you do not. You still answer its questions, verify its result, and report it.

The user's wording decides first. "Do it together with Codex", "race Codex", "have Codex do it too", "一起做", and "赛马" ask for parallel work. "Give it to Codex", "let Codex do it while you do something else", and "交给 Codex" ask for a hand-off. When the wording does not say, decide by whether a second independent attempt could change the result:

- Work in parallel when finding a good answer is the hard part, or when one missed finding matters: the root cause of a bug with several possible explanations, a design or an architecture, an algorithm or a proof, a code review or an audit, research, a draft of a text. Two different models find partly different things, so the two results together cover more than either one.
- Hand off when the instructions already determine the result (a mechanical edit, a format conversion, a lookup, a batch that follows a fixed procedure), when the approach is settled and a decisive acceptance check exists, when the task acts on the outside world and must happen once (a deploy, a migration, a push, a message), or when the user wants you free for other work.

If neither clearly applies, work in parallel. The user has the token budget for two attempts and would rather pay for the second one than lose what it would have found.

How to work in parallel:

1. Send Codex the task as the user stated it, with the same requirements, acceptance criteria, and established facts that you have. Leave out your own hypothesis, plan, and partial answer: an agent that is shown a conclusion tends to confirm it.
2. Start Codex in the background (see Host notes) and do the task yourself while it runs. Reach your own result before you read Codex's result or its log.
3. Two agents share one workspace, so only one of them may edit it. Run Codex with `-s read-only`. It returns its diagnosis, design, findings, or patch in its final message. You keep your own attempt out of the files as well until the comparison is done, unless the user told you to start editing.
4. Compare the two results. Look for what Codex has that you lack: a case that you missed, a simpler method, a defect that you did not see, a better sentence. Where the two differ, settle it with evidence, such as a test, a small input that separates the two answers, the code itself, or a check of the proof step. Do not settle it by keeping your own version or by taking the more confident wording. Agreement raises confidence but is not proof, because different models often make the same mistake; the acceptance check still has to pass.
5. If no check can settle a difference, continue Codex's session (see Continue a session): give it the specific point and your evidence, and ask it to defend or revise its answer. Stop after one or two rounds. If what remains is a matter of the user's preference, describe the trade-off and let the user decide.
6. Deliver one result. For code, pick one coherent version, bring over only the improvements that still fit it, and rerun the checks on the combined result, because parts that each work alone can fail together. Tell the user what both attempts agreed on, what you took from Codex, and where the two differed and how you settled it.

## Decide what to submit

Submit a bounded task whose result you can review. Best fits: math and algorithm problems, proofs, and complexity-critical code with a complete problem definition; also independent code review. Do not send prose for people to read; see the routing table above. Keep evolving requirements and decisions with the user.

Read-only tasks can run in parallel. Run one writing task per workspace at a time. Never widen permissions to get past a failure without the user's authorization.

## Write the task

Include only what changes the result:

- Goal: the behavior or answer needed.
- Context: relevant paths, reproduction steps, prior decisions, useful evidence. Codex finds other files itself.
- Boundaries: authorized edits, interfaces to preserve, actions that need a new decision.
- Acceptance: the checks or evidence that establish completion.

For a math or algorithm task, the statement decides the quality of the answer. Before sending, write down all of these, and settle open ones with the user rather than leaving them to Codex:

- Inputs and their types, bounds, and guarantees (sorted, distinct, connected, and so on).
- The objective or the claim to prove, in exact terms; how ties and degenerate cases are handled.
- Requirements on the result: complexity, exact or approximate answer, numeric precision or modulus.
- What to hand back: the method, a proof or derivation of its correctness, the complexity, the code if wanted, and a check, such as agreement with a brute force on small random cases.

State the execution contract: complete the authorized work and its relevant verification, make reasonable assumptions for routine gaps, and report. If information or permission is missing, finish the independent parts and name the exact blocker; do not add an approval step for work the user already authorized. Ask for the conclusion first, then evidence: changes or findings, commands actually run with their outcomes, and open issues. Use the task's language. Tests should cover the change's actual risks, not restate the code. End with the no-chain line above.

Shape the prompt the way OpenAI's GPT-6 guides recommend:

- Define completion before it starts: the outcome and the check that proves it. Tell it to keep working until that outcome is met; do not ask it to stop for review after a first implementation, which pulls it toward an early stop.
- Grant permission for safe steps explicitly, for example: run the relevant tests, fix failures caused by the change, and rerun them without asking. It otherwise tends to stop and ask when input could change the result.
- Name paths and reproduction steps, and only the one or two boundaries that matter. Drop itinerary-style steps, blanket "read these docs first" rules, and generic "always add tests" rules; it tests on its own, so name the smallest relevant check instead.
- Your instructions take precedence over its skills and AGENTS.md; say so when they may conflict, and ask it to name any skill or file that made it pause or change course.
- It under-uses subagents. For broad parallel work, say when to use its own subagents.
- Ask for the report in short prose paragraphs, main point first, lists only for parallel items.

## Run a task

Always pass `-s` explicitly: the user's Codex config may default to a wider sandbox. Send the task through stdin with a quoted heredoc whose delimiter does not occur in the task; never interpolate task text into the command. Redirect stderr to a log file so the transcript stays out of the conversation; stdout carries only Codex's final message.

```bash
[ -z "$AGENT_BRIDGE_PARENT" ] || { echo "refused: nested cross-agent delegation"; exit 1; }
mkdir -p ~/.agent-bridge/logs/codex; LOG=~/.agent-bridge/logs/codex/$(date +%Y%m%d-%H%M%S)-$$.log
AGENT_BRIDGE_PARENT=1 codex exec -s read-only -m gpt-6.3-astra -c agents.default_subagent_model="gpt-6.3-astra" --skip-git-repo-check - <<'CODEX_TASK' 2>"$LOG"
Problem: given n closed intervals [l_i, r_i], find the size of the largest subset in which every two intervals share at least one point.
Input: 1 <= n <= 2*10^5; integers 0 <= l_i <= r_i <= 10^9; intervals may repeat; touching endpoints count as sharing a point.
Required: an O(n log n) algorithm, a proof that it is correct, and a Python function solve(intervals) -> int.
Done when: the function agrees with a brute force over all subsets on 1000 random cases with n <= 8. Run that check and report the command and its result. Do not write files; put the code in the final message.
Answer with the result first, then the proof, then the code, then the check.

You are a delegated agent. Do the work yourself or with your own built-in subagents. Do not call other agent CLIs (claude, codex, agy) or any delegation skill.
CODEX_TASK
echo "exit=$? log=$LOG"; grep -m1 'session id:' "$LOG"
```

Permissions, one per run:

| Flag | Effect |
|---|---|
| `-s read-only` | Default. Inspect only. |
| `-s workspace-write` | Edit files inside the workspace; `--add-dir <dir>` adds other writable directories. |
| `--approve-for-me` | Workspace-write plus automatic review of escalation requests such as network access or paths outside the workspace. Used instead of `-s`. |
| `-s danger-full-access` | No filesystem isolation. Only with explicit user authorization. |

Options:

- `-c model_reasoning_effort="<level>"`: `low`, `medium`, `high`, `xhigh`, `max`, `ultra` (maximum reasoning plus Codex's automatic task delegation), or `persistent` (Codex keeps working on one long task without stopping, with a time budget of up to 24 hours). Omit to keep the user's configured default. Use low for lookups and mechanical edits, medium for routine work, high for complex implementation or debugging, xhigh or max for hard proofs, hard algorithm design, and tightly coupled problems. Use persistent only when the user asks for a long unattended run, state the deadline in the task, and start it in the background (see Host notes).
- `-c service_tier="priority"`: Fast mode at higher usage; `"default"` turns it off for one run. Omit to keep the user's setting.
- `-i <image>`: attach a screenshot or diagram (repeatable).
- `--ephemeral`: no persisted session, so no continuation.
- `--output-schema <file>`: constrain the final message to a JSON Schema when a later step parses it.
- `--json` with `-o <file>`: JSONL events on stdout and the final message in the file, for mechanical checks of commands and exit codes instead of the human transcript.

Progress of a running task: `tail -n 20 "$LOG"`. See Host notes for timeouts and background runs.

## Host notes

- Claude Code: set the Bash timeout to 600000 ms for foreground runs. For anything longer, run the same command with `run_in_background: true`; Claude Code notifies you when it exits, and TaskStop stops it when the user asks. Do not poll in a loop.
- Antigravity: the template must run outside the terminal sandbox, because it needs network access and writes under `~/.agent-bridge` and `~/.codex`. agy asks the user to approve the command each time. Allow rules cannot cover it: they do not match commands that redirect output to files. The user approves at the prompt, or runs agy with a tool permission setting that proceeds without asking. A headless `agy -p` host cannot ask at all and needs `--dangerously-skip-permissions`, which is the user's decision. For long runs, start the command in the background and check the log with `tail`.

## Review code

`codex exec review` runs Codex's built-in reviewer over a diff. A prompt is optional and scopes the review.

```bash
[ -z "$AGENT_BRIDGE_PARENT" ] || { echo "refused: nested cross-agent delegation"; exit 1; }
AGENT_BRIDGE_PARENT=1 codex exec review -m gpt-6.3-astra -c agents.default_subagent_model="gpt-6.3-astra" --uncommitted - <<'CODEX_TASK' 2>"$LOG"
Focus on concurrency and error handling in the payment module.
CODEX_TASK
```

Targets: `--uncommitted`, `--base <branch>`, or `--commit <sha>` (with optional `--title`). The review runs in the current directory.

## Continue a session

You are Codex's user for the session. A run is one turn of a conversation: when Codex asks a question, proposes an approach, or names a blocker, answer in the same session. Answer from what you know of the user's intent, and take decisions that are the user's (scope, a trade-off, a wider sandbox) to the user first.

The log header contains `session id: <uuid>`. Resume it so Codex keeps its context. `exec resume` has no `-s` or `-C`: set the sandbox with `-c` and run from the workspace.

```bash
[ -z "$AGENT_BRIDGE_PARENT" ] || { echo "refused: nested cross-agent delegation"; exit 1; }
AGENT_BRIDGE_PARENT=1 codex exec resume <session-id> -m gpt-6.3-astra -c agents.default_subagent_model="gpt-6.3-astra" --skip-git-repo-check -c sandbox_mode="workspace-write" - <<'CODEX_TASK' 2>"$LOG"
The acceptance check failed for the empty-input case. Fix it and rerun the relevant check.
CODEX_TASK
```

`codex exec fork <session-id> -m gpt-6.3-astra -c agents.default_subagent_model="gpt-6.3-astra" "<prompt>"` tries an alternative from the same starting point in a new session. Resumed sessions keep their earlier instructions; start a fresh task when that framing no longer fits.

## Verify

The log is the evidence: a header (model, sandbox, effort, session id), then one `exec` block per command with its working directory, result, and output, then the final message and tokens used. Compare Codex's claims with those blocks; `grep -n -A3 '^exec' "$LOG"` lists the commands. For write runs, inspect `git status` and `git diff`. For consequential changes, rerun the key acceptance check yourself or request an independent review in a fresh session.

A non-zero exit or an empty final message means the turn failed. Read the end of the log before retrying, and continue the session with targeted instructions rather than resubmitting a task that may already have changed files.

Recent runs: `ls -t ~/.agent-bridge/logs/codex | head`. Each file's header identifies the run.

## References

Codex CLI 0.177.3 listed `gpt-6.3-astra` in `codex debug models` on 2026-12-12, with the effort levels above; the model pin was checked by a test run, and `persistent` comes from that listing only and has not been run. Earlier checks against CLI 0.167.0 on 2026-11-10 covered the previous model pin and nesting guard by test runs; `exec review`, `fork`, `--approve-for-me`, and `--output-schema` from `codex exec --help` only. CLI: [non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode), [config reference](https://learn.chatgpt.com/codex/config-file/config-reference), [changelog](https://learn.chatgpt.com/docs/changelog). Prompting: [Using GPT-6](https://developers.openai.com/api/docs/guides/prompt-guidance), [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), [Codex prompting](https://learn.chatgpt.com/docs/prompting).
