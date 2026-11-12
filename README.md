![Claude Agent 教学示例](assets/readme/agent-course-cover.png)

# Claude Agent 教学示例

## 01｜本项目：从零实现 Agent

这是一个用 Python 从零构建 AI Agent 的教学项目。项目核心是 [build-agent-example/](build-agent-example/)：从一次模型调用开始，后续每一步都保留前一步的全部代码和能力，逐步加入循环、history、system prompt、工具、skills、memory、规划、子代理、团队协作、MCP 和 hooks。

这个仓库的重点不是封装一个生产框架，而是把 Agent 的关键组成拆开讲清楚。

| 你会学到 | 对应内容 |
|----------|----------|
| Agent 主循环 | 单次调用、连续对话、history、system prompt |
| Agent 动手能力 | tool use、skills、MCP |
| Agent 长期能力 | memory、用户画像、compact |
| Agent 协作能力 | plan、subagent、agent team |
| Agent 运行边界 | hooks 拦截、改写、审计 |
| Computer Use | 浏览器控制、桌面控制、观察与执行闭环；真实案例见 Emperor Agent |

配套资料包括 [ppt/](ppt/) 讲解页、[bilibili-transcripts/](bilibili-transcripts/) 视频转写稿，以及 `skills/`、`memory/`、`templates/` 演示资源。

---

## 02｜进阶项目推荐：Emperor Agent

<p align="center">
  <img src="assets/readme/emperoragent-wordmark.png" alt="Emperor Agent" width="560" />
</p>

学完本项目后，推荐继续看进阶项目：

**[TheSyart/emperor-agent](https://github.com/TheSyart/emperor-agent)**

Emperor Agent 是一个更完整的本地 Agent 项目，包含 Vue WebUI、多模型供应商、流式对话、tools、skills、memory、token telemetry 等能力。它不是本仓库里的教学 step，也不是本项目的附属代码，而是适合在学完基础后继续拆解的实战项目。

第十期 Computer Use 的真实案例就在 Emperor Agent 中。本仓库提供原理讲解课件，具体实现和实战应用请查看这个进阶项目。

两者关系很简单：

| 项目 | 定位 |
|------|------|
| 本项目 | 从零讲清楚 Agent 的基础零件 |
| Emperor Agent | 把这些零件组织成更完整的本地 Agent 项目 |

建议先跟完本项目的 `step01` 到 `step12`，再去看 Emperor Agent 如何组织界面、模型、工具、skills、记忆和运行边界。

---

## 03｜本项目内容指引

| 你想做什么 | 看哪里 |
|------------|--------|
| 先把代码跑起来 | [快速开始](#快速开始) |
| 按课程顺序学习 | [教学主线](#教学主线) |
| 查项目文件位置 | [目录结构](#目录结构) |
| 理解 memory 演示 | [记忆资源](#记忆资源) |
| 理解 skills 演示 | [Skills 系统](#skills-系统) |
| 录课或复习讲解 | [配套 PPT](#配套-ppt) 和 [视频转写稿](#视频转写稿) |
| 关注后续内容 | README 底部的 B 站和抖音二维码 |

## 快速开始

```bash
python -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env                      # 填入 ANTHROPIC_API_KEY / ANTHROPIC_MODEL

python build-agent-example/code/step01_single_call.py
```

## 目录结构

```text
build-agent-example/
├── code/                  step01-step12 教学代码
├── doc/                   step01-step12 同名讲解文档，统一教学结构
└── mcp_server_time.py     step11 MCP 本地 time server

skills/                    skill 演示资源，供 step06+ 读取
memory/                    memory 演示存储，供 step07+ 读取/写入
templates/                 USER.md 与 compact_prompt.md 等记忆模板
mcp_servers.json           step11 MCP server 配置，默认使用 .venv/bin/python
ppt/                       系列 HTML 课件，配图位于 ppt/assets/
bilibili-transcripts/      前七期视频的带时间戳纠错转写稿
assets/readme/             README 封面、二维码和图片资源
```

根目录不再保留完整 `agent/` 运行时；教学代码保持单文件可读。`skills/`、`memory/`、`templates/` 是演示资源，不删除。

## 教学主线

教学主线从基础代码实现延伸到 Emperor Agent 的 Computer Use 和群聊协作。下表按学习顺序编号。

`build-agent-example/code/step01` 到 `step12` 采用严格累积写法：后一步保留前一步的全部核心代码和能力，只在此基础上新增一个主题能力。也就是说，`step11 = step10 + MCP`，`step12 = step11 + Hooks`。

`build-agent-example/doc/step01` 到 `step12` 采用统一结构：问题、解决方案、工作原理、变更内容、试一试，便于按期阅读和录课。

| 序号 | 代码 / 实战项目 | 文档 / 课件 | 能力 | 新增概念 |
|------|------|------|------|----------|
| 1 | [step01_single_call.py](build-agent-example/code/step01_single_call.py) | [doc](build-agent-example/doc/step01_single_call.md) | 单次对话 | API 调用基础 |
| 2 | [step02_loop_no_memory.py](build-agent-example/code/step02_loop_no_memory.py) | [doc](build-agent-example/doc/step02_loop_no_memory.md) | 连续对话 | 循环交互，无记忆 |
| 3 | [step03_history.py](build-agent-example/code/step03_history.py) | [doc](build-agent-example/doc/step03_history.md) | 短期记忆 | `messages[]` history 回灌 |
| 4 | [step04_system_prompt.py](build-agent-example/code/step04_system_prompt.py) | [doc](build-agent-example/doc/step04_system_prompt.md) | 角色设定 | system prompt |
| 5 | [step05_tool_use.py](build-agent-example/code/step05_tool_use.py) | [doc](build-agent-example/doc/step05_tool_use.md) | Tool Use | 工具调用循环 |
| 6 | [step06_skills.py](build-agent-example/code/step06_skills.py) | [doc](build-agent-example/doc/step06_skills.md) | Skills | 按需加载 `skills/{name}/SKILL.md` |
| 7 | [step07_memory_system.py](build-agent-example/code/step07_memory_system.py) | [doc](build-agent-example/doc/step07_memory_system.md) | 记忆系统 | raw history、长期记忆、用户画像、compact |
| 8 | [step08_plan_todolist.py](build-agent-example/code/step08_plan_todolist.py) | [doc](build-agent-example/doc/step08_plan_todolist.md) | 任务规划 | `update_todos` todolist |
| 9 | [step09_subagent.py](build-agent-example/code/step09_subagent.py) | [doc](build-agent-example/doc/step09_subagent.md) | 子代理 | 独立上下文 + 多身份 + 并发派遣 |
| 10 | [step10_agent_team.py](build-agent-example/code/step10_agent_team.py) | [doc](build-agent-example/doc/step10_agent_team.md) | Agent Team | 持久队友 + inbox + team 状态 |
| 11 | [step11_mcp.py](build-agent-example/code/step11_mcp.py) | [doc](build-agent-example/doc/step11_mcp.md) | MCP | 外部工具服务器 + stdio transport |
| 12 | [step12_hooks.py](build-agent-example/code/step12_hooks.py) | [doc](build-agent-example/doc/step12_hooks.md) | Hooks | Before/After 拦截、改写、审计 |
| 13 | [Emperor Agent 实战](https://github.com/TheSyart/emperor-agent)（本仓库无独立示例代码） | [课件](ppt/第十期-ComputerUse.html) | Computer Use | 浏览器控制、桌面控制；观察 → 定位与判断 → 执行 → 再观察 |
| 14 | [Emperor Agent 实战](https://github.com/TheSyart/emperor-agent) | [课件](ppt/第十二期-群聊多Agent协作.html) | 群聊协作 | 长期角色、MCP / Skill / 记忆、点名与统筹、按依赖交付 |
| 附录 | [sp_mcp-skill-tool.py](build-agent-example/code/sp_mcp-skill-tool.py) | [doc](build-agent-example/doc/sp_mcp-skill-tool.md) | MCP × Skill × Tool | MCP 接单、Skill 加载 SOP、Tool 执行 |

## 记忆资源

step07 以后会读取并写入这些文件：

| 文件 | 作用 |
|------|------|
| `memory/history.jsonl` | 原始对话流水 |
| `memory/YYYY-MM-DD.md` | 情景记忆 |
| `memory/MEMORY.md` | 长期核心记忆，每轮注入 prompt |
| `templates/USER.md` | 用户画像和稳定偏好 |
| `templates/agent/compact_prompt.md` | 压缩旧对话的提示词模板 |

代码只在文件缺失时创建默认内容，不会覆盖已有记忆。

## Skills 系统

`skills/{name}/SKILL.md` 用 YAML frontmatter 描述触发条件，Markdown 写知识内容。Agent 在需要时通过 `load_skill` 工具按需加载，避免把所有知识一次性塞进 system prompt。

当前内置技能包括 `clawhub`、`ddg-web-search`、`github`、`red-braised-pork`、`skill-creator`、`summarize`、`weather`。

## 配套 PPT

课件按视频期数排列，与教学代码的 `step` 编号独立。第十期 Computer Use 讲解浏览器控制、桌面控制和“观察 → 定位与判断 → 执行 → 再观察”闭环。本仓库仅提供课件，无配套示例代码；真实案例见前文推荐的进阶项目 [Emperor Agent](https://github.com/TheSyart/emperor-agent)。

- [第一期：什么是 agent](ppt/第一期-什么是agent.html)
- [第二期：手搓 agent](ppt/第二期-手搓agent.html)
- [第三期：记忆系统](ppt/第三期-记忆系统.html)
- [第四期：Agent 任务规划](ppt/第四期-agent任务规划.html)
- [第五期：Agent 子代理的实现](ppt/第五期-agent子代理的实现.html)
- [第六期：Agent Team 团队协作](ppt/第六期-agent团队协作.html)
- [第七期：Tool / Skill / MCP 三者辨析](ppt/第七期-tool-skill-mcp.html)
- [第八期：Hooks 生命周期](ppt/第八期-hooks生命周期.html)
- [第九期：目标驱动 Agent](ppt/第九期-目标驱动agent.html)
- [第十期：Computer Use](ppt/第十期-ComputerUse.html)（仅课件，无示例代码）

- [第十二期 · 当 Agent 成了群友](ppt/第十二期-群聊多Agent协作.html)（从 @ 点名到多人交付）

  承接上一期的内外部子智能体调度。这一期把常做的工作交给长期角色，为研究员接入 MCP、配置核查 Skill，再用记忆保留交付偏好。以 AI 编程工具周报为例，同一位研究员可以单聊，也可以加入群聊。Emperor 统筹分工，两份清单齐备后进入写作和复核，核查稿回到群里供成员点名追问。课件同时解释了这种交互与 Grok Bot 的相似之处，以及群聊消息和任务推进各自承担的职责。

  课件对应本期成片，含讲者备注和对应时间点。下载 HTML 即可离线打开。

## 视频转写稿

前七期 B 站视频已转写为带时间戳的纠错文本，按期单独保存：

- [第一期：什么是 Agent](bilibili-transcripts/01-什么是Agent.txt)
- [第二期：百行代码从零手搓 Agent](bilibili-transcripts/02-百行代码从零手搓Agent.txt)
- [第三期：个人 Agent 记忆系统的实现](bilibili-transcripts/03-个人Agent记忆系统的实现.txt)
- [第四期：Agent 的任务规划](bilibili-transcripts/04-Agent的任务规划.txt)
- [第五期：子代理实现](bilibili-transcripts/05-子代理实现.txt)
- [第六期：Agent Team 团队协作](bilibili-transcripts/06-Agent-Team团队协作.txt)
- [第七期：MCP、Skill、Tool](bilibili-transcripts/07-MCP-Skill-Tool.txt)

## 关注账号

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/qrcode-bilibili-xiaodan-ai.jpg" alt="B 站账号二维码：小单说 AI" width="280" />
      <br />
      <strong>B 站：小单说 AI</strong>
      <br />
      UID: 1452412374
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/qrcode-douyin-xiaodan-ai.jpg" alt="抖音账号二维码：小单说 AI" width="280" />
      <br />
      <strong>抖音：@小单说 AI</strong>
      <br />
      抖音号：23329202234
    </td>
  </tr>
</table>
