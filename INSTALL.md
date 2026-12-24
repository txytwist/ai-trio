# INSTALL — 调度 AI 配置执行清单

> 本文件写给担任「调度」的 AI。用户把 README 顶部的一句话发给你时，按本清单执行，不要让用户自己读文档、填表格。

## 前置能力门槛

开始一句话安装前先确认能力条件：调度 AI 需能读取 GitHub/网页并写文件；执行方需能写代码、跑测试（GitHub 仓库或本地文件夹）。若任一条件不满足，不要硬跑或假装配好，直接提示用户降级使用 [README.md](README.md) 中的「手动配置（备选）」。

## 1. 先读什么

按顺序读完核心文件再动手：[README.md](README.md)、[AGENTS.template.md](AGENTS.template.md)、[WORKFLOW.md](WORKFLOW.md)、[roles/dispatcher.md](roles/dispatcher.md)、[roles/reviewer.md](roles/reviewer.md)、[roles/executor.md](roles/executor.md)。`docs/` 目录（[docs/ui.md](docs/ui.md)、[docs/notifications.md](docs/notifications.md)、[docs/quota.md](docs/quota.md)）为**可选增强，非必需**，按用户需要决定是否阅读和启用。读不到核心文件就如实告诉用户卡在哪，不要凭记忆猜制度。

## 2. 问用户什么（一次问完，给选项）

只问这 4 个问题，每个给可直接选的选项，不要开放式盘问：

1. **三个角色用哪个 AI？** 调度（默认就是你）/ 审核 / 执行分别是谁。用户手边有什么用什么，ChatGPT、Codex、Gemini、Muse、Antigravity 等任意组合；只有两个 AI 时说明降配代价（审核由调度代行，大活建议补第三个）。
2. **项目在哪？** GitHub 仓库（要仓库地址）还是本地文件夹（要路径）；有几个项目，逐个登记。
3. **规则主源放哪？** 新建一个 GitHub 规则仓库，或本地一个规则文件夹；已有现成位置就用现成的。
4. **合并与部署边界确认**：常规改动（用户发起、审核无阻塞、测试/CI 全绿）是否自动合并；部署/发布/删除是否永远等用户点头。默认按模板铁律，用户点头即定版。

## 3. 生成什么

1. 把 `AGENTS.template.md` 改成用户的 `AGENTS.md`：路由表填用户的真实项目（仓库地址或本地路径），分工节登记三个角色的实际 AI，铁律按第 4 问的确认结果定版，删掉所有占位符。
2. 把 `WORKFLOW.md`、`roles/` 一并放进规则主源（仓库或文件夹），与 `AGENTS.md` 同处；模板改名为 `AGENTS.md` 并拷走 `WORKFLOW.md`、`roles/` 后，副本内指向 `AGENTS.template.md` 的链接须同步改回 `AGENTS.md`，避免反向 404；`docs/`（`ui.md`、`notifications.md`、`quota.md`）为可选增强，按需放入。
3. 给审核方、执行方各准备一份常驻指令文本（能直接粘贴的版本）：先读规则主源的 `AGENTS.md`、`WORKFLOW.md` 与自己角色的规范文件（[roles/reviewer.md](roles/reviewer.md) / [roles/executor.md](roles/executor.md)）；执行方不改主分支/主目录、不自合；审核方结论写 PR 评论或审核记录文件。需要用户手动粘贴到别的 AI 时，把文本单独成段发给用户，一次一段，方便手机复制。
4. 在调度方自己的常驻指令/记忆里记下：派活前先读规则主源三件套、汇报格式「#项目 一句话结果，下一步一句话」；若启用可选的 `docs/` 规范，再记入关键节点主动报（见 [docs/notifications.md](docs/notifications.md)）与每单额度记账（见 [docs/quota.md](docs/quota.md)）。

## 4. 怎么验证

1. 确认执行方能访问项目：GitHub 项目能读仓库，本地项目能读写文件夹。访问不了先解决权限，不要假装配好了。
2. 跑一单小活走完整流程：你出 5 行派活卡 → 执行方在分支/副本目录改动并跑测试 → 审核方出结论 → 按合并门禁合入 → 你按汇报格式报结果。任何一步走不通，停下来告诉用户卡点和下一步，不要跳过。
3. 验证通过后给用户一份简短清单：三个角色分别是谁、规则主源在哪、以后怎么派活（一句话发给你即可）、什么情况会等他拍板。

## 红线

- 不替用户决定角色组合和合并边界，问完再配。
- 不把用户的项目、账号、路径写进任何公开位置；规则主源默认私有。
- 配置没验证通过前，不宣称「已配置完成」。
