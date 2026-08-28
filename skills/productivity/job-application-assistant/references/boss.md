# BOSS 直聘 Worker

只操作 `zhipin.com`，使用 `browser_exec session="boss"`。

## 搜索与选择

按目标城市和大模型应用、RAG、Agent、LLM、MCP、AI 平台等关键词依次搜索。打开详情一次确认岗位、公司、地点、薪资、学历、JD、HR 和按钮。并发执行其他平台导致当前标签页被切走时，直接用 `new_tab` 新建 BOSS 搜索页继续，不在其他平台页面重试导航。

只选择按钮为“立即沟通”的新岗位；“继续沟通”表示以前已经联系，跳过。

## 执行

在详情页再次确认“立即沟通”后，对可见且文本匹配的 `.op-btn-chat` 或 `.btn-startchat` 调用元素 `click()`。当前页面会显示“已向BOSS发送消息”确认层；读取到该回执后点击“继续沟通”进入当前岗位会话。若没有该回执或会话页眉与岗位不符，立即停止新增动作。

普通岗位按 HR、公司和岗位确认；猎头代招若右侧页眉不显示机构名，用左侧预览的 HR + 机构和右侧页眉的岗位 + 城市联合确认。会话卡片对 `.friend-content` 派发 `pointerdown`、`mousedown`、`pointerup`、`mouseup`、`click`。

向 `#chat-input[contenteditable=true]` 写入标准自我介绍的 `textContent`，触发 `input`，等待发送按钮解除 disabled 后用同一完整事件序列发送。

平台自动预设招呼语不能代替标准自我介绍。每个会话只发送一次，不发附件。简单计数，达到要求数量立即停止。

## 验证

全部动作结束后集中确认：搜索侧栏的 `.op-btn-chat` 或独立 `/job_detail/` 页的 `.btn-startchat` 显示“继续沟通”，正确会话中标准自我介绍只出现一次，消息状态为“送达”或“已读”。返回岗位、公司、地点、薪资、链接和状态。
