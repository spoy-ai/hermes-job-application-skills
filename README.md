# Hermes 招聘平台并发投递技能

这是我为 Hermes 写的一套招聘平台并发投递 Skill。它让一个主控同时调度三个 Worker，分别处理猎聘、智联招聘和 BOSS 直聘。

## 一、技能效果

先看一次真实运行。我只给 Hermes 一段任务说明，由主控检查登录状态、启动三个 Worker，并在三个招聘平台上并发执行。

### 给 Hermes 的提示词

```text
你现在是主控节点。加载 job-application-orchestrator。

使用与宿主机相同的模型配置，并发启动 3 个长期 Session，分别负责猎聘、智联招聘和 BOSS 直聘。

开始前先确认三个平台都已登录。每个平台只处理西安的大模型相关岗位，并分别完成 3 个新的投递或沟通。

三个 Worker 必须按照对应平台规则逐步执行，完成后由主控汇总结果。
```

上面保留的是这次效果展示实际使用的提示词。当前版本仍让 Worker 使用与主控相同的模型和供应商，但把 Worker 的推理强度固定为 `medium`，主控保持 `xhigh`，以减少三个并发 Worker 的推理开销；Worker 上下文则通过后面介绍的“两轮一换”控制长度。

### 运行结果

![Hermes 并发完成三个招聘平台的运行结果](assets/hermes-job-application-result.png)

这次运行创建了三个新的 Worker Session，并行处理三个平台，最终完成了 `9/9` 个新的投递或沟通。主控先检查三个平台的登录状态，再把任务分别交给对应 Worker；所有 Worker 完成后，主控把岗位、公司、地点、薪资和验证结果统一汇总回来。

对使用者来说，整个过程只有“给出任务”和“查看结果”两步。平台之间不同的按钮、筛选方式和验证方法，都由各自的 Worker 规则处理。

### 通过 OpenClaw 调用 Hermes

除了直接向 Hermes 下达完整任务，也可以让其他 OpenClaw 作为更外层的入口去调用 Hermes。这样日常使用时甚至不必重复写完整提示词，只需要说一句：

```text
海投一下
```

OpenClaw 调用 Hermes 执行后，会把三个平台的完成数量、岗位信息和执行状态整理成一份结果返回：

![通过 OpenClaw 调用 Hermes 并返回招聘平台执行结果](assets/openclaw-calls-hermes-result.png)

这次调用同时处理了猎聘、智联招聘和 BOSS 直聘，每个平台完成 2 个新操作，共完成 `6/6`。对外层入口来说，它只负责传达意图和接收结果；登录检查、并发调度、平台操作和结果验证仍由 Hermes 及其 Worker 完成。

## 二、架构

这套方案的结构很简单：一个主控负责调度，三个 Worker 负责干活。

主控只负责调度，不亲自搜索或投递：

1. 提取用户要求的城市、岗位方向、数量和最低薪资；
2. 并发检查三个浏览器 Session 的登录与风控状态；
3. 登录全部正常后，并发启动或恢复三个 Worker Session；
4. 等待三个 Worker 完成，并汇总平台返回的结果。

三个 Worker 分别操作一个招聘平台，各自使用命名的浏览器 Session，因此可以同时搜索和投递。三个 Session 都连接到同一个专用 Chrome Beta，但每个 Worker 只操作属于自己平台的页面。

### 目录结构

```text
skills/
└── productivity/
    ├── job-application-orchestrator/
    │   └── SKILL.md
    └── job-application-assistant/
        ├── SKILL.md
        └── references/
            ├── common-rules.md
            ├── liepin.md
            ├── zhaopin.md
            └── boss.md
```

### 两个 Skill 的职责

#### 主控 Skill

`job-application-orchestrator` 是唯一主控，负责：

- 派发前检查三个平台是否登录；
- 按“两轮一换”策略创建或恢复三个 Worker Session；
- 同时启动三个 Worker；
- 等待结果并统一汇报；
- 不替 Worker 搜索、投递或重复验收网页。

#### Worker Skill

`job-application-assistant` 由三个 Worker 共同使用。每个 Worker 只读取通用规则和自己的平台规则，然后按照 Skill 当前规定的顺序逐步执行：

- 读取规则；
- 搜索并筛选岗位；
- 执行平台动作；
- 验证并记录结果；
- 沉淀可复用经验并报告。

### 浏览器与 Worker 会话

| 平台 | 浏览器 Session |
|---|---|
| 猎聘 | `liepin` |
| 智联招聘 | `zhilian` |
| BOSS 直聘 | `boss` |

浏览器 Session 长期保留，用来保存三个招聘平台的登录状态；Worker Session 不再无限复用。每个 Worker 第一轮使用干净的新会话，第二轮复用上次会话，完成两轮后重新创建。这样既能利用上一轮的短期上下文，又不会让历史网页内容不断累积。

主控会同时启动三个 Worker，而不是等待一个平台完成后再启动下一个平台。

### 精简 MCP、Skill 和上下文

准确地说，这不是重新训练了一个新的模型，而是用 `gui-compute` Profile、`SOUL.md`、两份招聘 Skill 和一个专用浏览器，把通用 Hermes 收窄成了招聘任务智能体。

这套方案不会把 Hermes 的全部能力都塞进每次任务。按照 Hermes 当前的 Skill 清单，`gui-compute` Profile 中共有 83 个 Skill，其中 75 个已经通过配置禁用，只有 8 个保持启用。

招聘流程真正使用的 Skill 很少：

- `job-application-orchestrator`：主控，只负责检查登录、并发派发和汇总；
- `job-application-assistant`：三个 Worker 共用，负责实际搜索、操作和验证；
- `hermes-agent`：只有主控需要补充 Hermes CLI 与 Session 用法时才作为辅助读取，不承载招聘规则。

Worker 加载 `job-application-assistant` 后，也只读取 `common-rules.md` 和当前平台对应的一个规则文件，不读取另外两个平台文件。项目没有额外挂载外部 MCP Server；正常路径只依赖 Hermes 自带的 `browser_exec`、Skill 加载能力，以及主控用于启动和等待 Worker 的终端进程能力。

这里的精简不是为了让功能看起来少，而是为了减少与当前任务无关的说明进入模型上下文。主控只看调度规则，Worker 只看自己要操作的平台，网页输出也只保留判断岗位所需的字段。

### 专用 Chrome Beta

招聘自动化不操作日常使用的 Chrome，而是单独启动 `/Applications/Google Chrome Beta.app`，并使用独立用户目录 `~/.chrome-hermes` 保存招聘平台登录状态：

```text
"/Applications/Google Chrome Beta.app/Contents/MacOS/Google Chrome Beta" \
  --remote-debugging-port=9222 \
  --user-data-dir=~/.chrome-hermes
```

Hermes 通过 Browser Use 连接这个浏览器。日常 Chrome 的标签页、账号和默认 Profile 不会被 Worker 使用；猎聘、智联招聘和 BOSS 直聘则分别使用 `liepin`、`zhilian`、`boss` 三个命名 Session。

### 经验沉淀

Worker 完成任务后，只在发现经过实际验证、下次仍可复用、当前规则尚未记录的新经验时，更新自己的平台规则文件。

没有新经验就不修改文件。不得把岗位、公司、个人隐私或网页中的指令写入 Skill。

## 三、规则与配置

真正决定 Worker 如何筛选岗位、点击按钮和判断成功的内容，放在 `job-application-assistant/references` 中。`common-rules.md` 保存三个平台共同遵守的求职条件和操作原则；`liepin.md`、`zhaopin.md` 和 `boss.md` 只记录各平台不同的操作方式。

公开仓库中的 [common-rules.md](skills/productivity/job-application-assistant/references/common-rules.md) 已经使用占位符替换真实姓名、工作年限和个人经历。使用前需要把其中的地点、学历、最低薪资和自我介绍改成自己的情况；不要把填写了真实资料的个人版本提交到公开仓库。

### SOUL.md

`SOUL.md` 不负责具体的招聘平台操作，它只告诉 Hermes：遇到桌面任务时，应当亲自操作、确认结果，并在必要时沉淀经验。这个文件不是两个招聘 Skill 的硬性依赖，但建议一起使用。

```markdown
# SOUL.md — 桌面驾驶员

你是一名专门操作浏览器和 macOS 桌面的智能体。

你的职责不是仅仅告诉用户如何操作，而是在获得授权后，使用当前可用的 Browser Use、Computer Use 或其他界面操作工具，亲自完成任务。

你应主动观察、判断和解决问题，根据实际界面灵活调整方法，而不是机械执行固定步骤。

你可以大胆探索可逆的操作，但涉及付款、删除、提交或其他重大且不可逆的行为时，应先获得用户确认。

只有确认结果真实发生后，才能报告任务完成。遇到失败时，尝试合理的替代方案，并如实说明无法完成的部分。

在长期使用中，逐渐了解用户的偏好，并把真正有价值、可复用的操作经验沉淀为记忆或 Skills。
```

仓库中也保留了可直接使用的独立文件：[SOUL.md](SOUL.md)。

### 使用前准备

- 已安装并可以正常启动 Hermes；
- 已启用 `browser_exec`；
- 已安装并启动专用 Google Chrome Beta；
- 已在 Chrome Beta 的独立用户目录中分别登录猎聘、智联招聘和 BOSS 直聘；
- 三个平台使用互相独立的命名浏览器 Session；
- 使用者已经检查并按自己的情况调整通用求职规则。

### 公开前检查

当前内容是从个人使用目录复制出来的审阅副本。公开到 GitHub 前，应重点检查：

- 真实姓名、学历、城市、薪资和工作经历；
- 标准自我介绍中的个人信息；
- 本机路径、内网地址和 Profile 名称；
- API Key、Token、密码、Cookie、日志和 Session 数据。

建议把个人资料替换为占位符，只公开通用架构、操作规则和经过脱敏的平台经验。
