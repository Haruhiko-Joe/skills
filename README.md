# Skills

一组用于扩展 Agent 能力的skills集合。

这个项目写给不缺 token、所有任务都想用最好的模型的人，也写给想把手头 Claude Code、Codex、Antigravity 几家订阅都用足的人。所以这里的 skill 不为省 token 做取舍：模型固定用各家最强的那一个，不会为了省额度换成小模型；一个任务值得让两家各做一遍时，就让两家各做一遍。

## 技能列表

### build-agent-system

设计和构建 AI Agent 系统的指南，支持 Codex SDK、Claude Agent SDK 和 Antigravity SDK。涵盖多 Agent 编排、Agent 工作流及自动化流水线。

- [build-agent-system](build-agent-system/)

### agy-delegation / claude-delegation / codex-delegation

让 Claude Code、Codex、Antigravity 三家互相委派任务。每个 skill 对应一个被调用方，直接调用它的 CLI（`agy -p`、`claude -p`、`codex exec`），装在另外两家里：

| 宿主 | 安装的 skill | 目录 |
|---|---|---|
| Claude Code | agy-delegation、codex-delegation | `~/.claude/skills/` |
| Antigravity | claude-delegation、codex-delegation | `~/.gemini/config/skills/` |
| Codex | claude-delegation、agy-delegation | `~/.codex/skills/` |

```bash
./install-delegation.sh          # 复制到三家的 skill 目录；改了 skill 后用 --force 重跑覆盖
```

防环：每个 skill 的命令模板先检查 `AGENT_BRIDGE_PARENT`，已设置就拒绝启动；启动被调用方时设置 `AGENT_BRIDGE_PARENT=1`，子进程和它的 shell 工具都会继承。所以被委派出去的 agent 只能自己做或用自家的原生 subagent，不能再跨家委派。模型固定：Claude 只用 Opus 5.5 或 Fable 5.2，OpenAI 只用 `gpt-6.2-astra`，Google 只用 Gemini 4 Carbon，它们自己开的 subagent 也一样。触发条件：只有你明确要求时才会委派，也就是你点名了某一家，或者直接说把任务委派出去。宿主模型不会因为自己判断某个任务适合另一家，就把它派出去；没有明确要求时它自己做。你要求委派但没有点名时，按下面的分工选：定义完整的数学和算法题交给 Codex；写给人读的文字交给 Antigravity，安全漏洞审计、开放式调研，以及对复杂架构或代码的第二意见也可以交给它；在真实仓库里改代码、调试、评审交给 Claude。委派有两种做法，宿主模型在发任务前先选一种。第一种是一起做（赛马）：宿主和被委派的 agent 各自独立把任务完整做一遍，宿主做完自己的再看对方的结果，对比两份结果，用测试或代码这类证据判断分歧，把对方有而自己没有的部分吸收进来，最后交一份结果，并说明哪些来自对方、哪里有分歧、分歧是怎么判断的。第二种是彻底交出去：对方做，宿主自己不做，但是仍然要回答对方的问题、验证结果、向你汇报。你说了「一起做」「赛马」或者「交给它」，就按你说的做；你没说时，有判断空间的任务（查 bug 根因、方案设计、算法和证明、评审和审计、调研、写稿）一起做，结果已经由指令决定的任务（机械修改、格式转换、查找、按固定流程跑的批处理）、方案已定并且有明确验收检查的任务、只能执行一次的操作（部署、迁移、推送）交出去；两边都不明显时一起做。两个 agent 共用一个工作区，所以一起做的时候被委派方只读，把诊断、方案或补丁写在回复里，文件只由一方改。宿主模型是被委派 agent 的用户：对方给出计划、提问或有操作被拒时，宿主在同一个会话里回复（批准、纠正、回答），该由你决定的事再来问你。任务正文的写法按三家官方提示词指南写在各自的 SKILL.md 里。

- [agy-delegation](agy-delegation/)：写作、润色、翻译、安全审计、开放式调研、第二意见，以及想用 Antigravity 额度跑的任务
- [claude-delegation](claude-delegation/)：代码实现、调试、评审、仓库分析
- [codex-delegation](codex-delegation/)：代码实现、调查、算法、评审

### web-delegation

让本地 agent 用上只在网页端才有的功能：ChatGPT 的 GPT-6 Pro 和 Deep research，Gemini 的 Deep Research。主 agent 写提示词，然后用 `codex exec` 启动一个 Codex（GPT-6.2 Sol），由它打开你已登录的 Chrome，在网页上选好模式、提交提示词、等结果，再把结果存成文件交回来。你点名要用时会触发；主 agent 觉得任务超出自己本地能做好的范围时，也可以提议「要不我让 Pro 来做」「我跑个 deep research」，或者不问直接去做。

`./install-delegation.sh` 会把它装进三家的 skill 目录。用之前你需要自己做一次设置：在 ChatGPT 桌面应用的 Settings → Computer Use 里装好 Chrome，然后在 Manage 里把 `chatgpt.com` 和 `gemini.google.com` 加进允许列表。

实测状态（2026-11-30，Codex CLI 0.172.0）：GPT-6 Pro 完整跑通；ChatGPT 的 Deep research 能提交并开始调研，保存报告这一步还没有验证；Gemini 的 Deep Research 提交失败，原因还没有查明。一次只跑一个任务，同时跑多个时标签页会互相干扰。

OpenAI 的使用条款禁止「自动或以程序方式提取数据或输出」，Google 的条款禁止违反 robots.txt 的自动访问，所以用不用由你自己判断。

- [web-delegation](web-delegation/)

### rebuttal-writing

学术会议论文审稿回复（Rebuttal / Author Response，如 ICLR、NeurIPS、ICML、CVPR、ACL 等）的写作与核查指南。涵盖 `W -> Q` 严格排序、提炼审稿人真实质疑、数据表格自包含（假设审稿人不看修订稿）、多评判模型交叉核验加分歧全量人工核验、常见质疑回应模板、论文与 `pdfdiff` 一致性核查，以及 OpenReview 公式转义检查。

- [rebuttal-writing](rebuttal-writing/)
