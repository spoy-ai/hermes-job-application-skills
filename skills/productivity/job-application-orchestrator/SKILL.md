---
name: job-application-orchestrator
description: Use when coordinating parallel job applications on Liepin, Zhaopin, and BOSS.
metadata:
  hermes:
    tags: [jobs, orchestration, sessions]
    related_skills: [job-application-assistant]
---

# 求职投递主控

主控只负责登录检查、并行派发和结果汇总；不搜索岗位、不投递、不做网页二次验收。

## 固定浏览器与 Worker 会话策略

| 平台 | Browser Session |
|---|---|
| 猎聘 | `liepin` |
| 智联 | `zhilian` |
| BOSS 直聘 | `boss` |

三个 Browser Session 长期复用以保留登录态。每个 Hermes Worker Session 最多执行两轮：第一轮新建干净会话，紧接着的第二轮恢复同一会话，第二轮结束后轮换；平台经验由 `job-application-assistant` Skill 持久保存，避免历史网页输出无限增长。

## 默认要求

- 默认地点：西安。
- 用户给一个数量 N 时，三个平台各做 N 个；分别给数量时按平台执行。
- 只选大模型相关岗位，月薪区间下限必须不低于 12K；薪资不明不投。用户要求更高下限时按更高值。
- 三个平台独立并行；一个平台受阻不影响另外两个。

## 流程

1. 提取地点、每平台数量、岗位方向和最低薪资。
2. 用 `liepin`、`zhilian`、`boss` 三个 browser session 并发做一次轻量登录/风控检查。只确认网站可访问、账号已登录且没有验证码；不要搜索岗位。
3. 对检查通过的平台同轮并发派发 Worker：第一轮新建会话，第二轮恢复上一轮返回的 Session ID；已经执行过两轮则重新新建。
4. 并行等待原进程。等待超时只表示仍在运行，继续等待同一进程，不要重启。
5. 直接汇总 Worker 返回的岗位、公司、地点、薪资、链接和平台成功状态；不重新打开网页。

## 登录检查恢复

- 智联首页可能在已登录时仍渲染“登录/注册”，不得只凭该字样判定登出。先打开 `https://i.zhaopin.com/`：出现“欢迎回来”、用户姓名和“我的投递”即为已登录；若被引导登录才判定失效。
- `127.0.0.1:9222 connection refused`：启动专用 `/Applications/Google Chrome Beta.app`，参数 `--remote-debugging-port=9222 --user-data-dir=~/.chrome-hermes`，端口就绪后只重试一次。
- 9222 被其他 Chrome 占用或返回 403：不结束进程，请用户处理远程调试授权或退出占用端口的日常 Chrome。
- 首次得到 `about:blank`：执行 `ensure_real_tab()`，再用 `goto_url()` 重试同一地址一次。

## Worker 提示词模板

```text
上轮反馈（没有就省略）：【一句话说明做得好的地方，或本轮需要替换的已验证慢路径】
你已加载 job-application-assistant。你是【平台】Worker，只操作 browser_exec session=【Browser Session】。
只在【地点】寻找【方向】，恰好【N】个。薪资区间下限必须不低于【最低薪资】K，薪资不明不投。
按 Skill 的简单顺序执行：按结果顺序找，详情页一次确认地点、薪资、学历、方向和是否投过；符合就操作并简单计数，达到 N 立即停止；最后集中做一次平台验证。动作状态不明时停止，不拿备选补位。返回岗位、公司、地点、薪资、链接和状态。
尽量合并为三批 browser_exec：搜索与候选提取、批量操作、集中终验。工具输出只保留岗位、公司、地点、薪资、学历、JD 核心摘要、按钮和链接；不要返回整页 DOM、完整 JD 或推荐职位列表。只有真实阻塞才增加调用。
```

## 派发方式

固定使用 `gui-compute` Profile并预加载 `job-application-assistant`。招聘 Worker 统一使用 `gpt-5.6-sol-900k`、`openai-codex`、`medium` Reasoning；总控保持 Profile 默认的 `xhigh`。第一轮不带 `--resume`，第二轮用上一轮返回的 Session ID 恢复并显式覆盖相同 Worker 模型配置，随后轮换。

```text
# 第一轮：新建
hermes -p gui-compute chat -Q -m gpt-5.6-sol-900k --provider openai-codex --reasoning medium --skills job-application-assistant -q <PLATFORM_PROMPT>

# 第二轮：热复用一次
hermes -p gui-compute chat -Q -m gpt-5.6-sol-900k --provider openai-codex --reasoning medium --resume <LAST_SESSION_ID> -q <PLATFORM_PROMPT>
```

三个 `terminal(background=true, notify=true)` 同轮并发发出，再并行 `process(action="wait")`。某个平台失败就报告原因；主控不补投，也不影响其他平台。

## Worker 反馈

- 表扬的目的是真实反馈有效做法，帮助下轮更快、更稳，不是礼貌性往返。
- 不在任务完成后单独启动 Worker 只为让它回复“收到”，也不等待表扬回执。
- 把上一轮的一句反馈放在下一次真实任务提示词开头；做得好就明确保留哪条快路径，遇到已验证坑点就明确要求用更快路径替换旧路径。
- 平台坑点仍只由 Worker 在真实任务内按对应平台 Skill 规则沉淀；主控不追加独立复盘轮次。