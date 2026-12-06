---
name: lqhd-company-flush
description: |
  特易 CRM 客户同步快捷命令：调用 lqhd-teyi-crm-sync 技能，用 Qoder Browser Agent 操作已连接的 Edge，打开 https://et.topease.net → 登录确认 → CRM 筛选「已建档」客户 → 导出 → 交子代理背调入库 → 回写 CRM（已入库改「已背调」，淘汰改「无意向」）→ 对账汇总。
---

Load the `lqhd-teyi-crm-sync` skill from `skills/lqhd-teyi-crm-sync/SKILL.md` and execute its full seven-phase pipeline. This command is a shortcut entry point for the Teyi CRM sync workflow — do not improvise a different flow.

Say in Chinese to the user that you are running the Teyi CRM sync (特易 CRM 同步), then follow these steps strictly:

0. **Profile Gate first (hard gate).** Before any browser action, verify a valid user company profile exists **only via the workbench MCP** (`get-app-data`, `key: "user-profile"`, `raw: true`). Never read, create or write `<working directory>/profile/` or `profile/profile.md`. If MCP is unavailable, the key is absent, empty, or an unfilled template skeleton, **refuse to work** — reply "拒绝工作：工作台没有有效的用户画像（AppData user-profile）。请提供企业简介 / 产品目录 / 官网资料，我会通过 MCP 写入画像后继续。" and stop; do not export, process or write back anything. The only permitted action is to ask for materials so the Lead can run `lqhd-user-profile`.
1. **Read the skill first.** Open `skills/lqhd-teyi-crm-sync/SKILL.md` in full and treat it as the authoritative procedure. All rules, phases, paths and guardrails in it apply verbatim; this command adds nothing and overrides nothing.
2. **Do NOT confuse this with `lqhd-flush-agent`.** That subagent sources overseas buyer leads by industry/region/size and has nothing to do with the Teyi CRM. This command is about Teyi CRM customers with status 已建档, driven through Qoder's Browser Agent on the user's connected Microsoft Edge.
3. **Run all seven phases in order**: open https://et.topease.net in the connected Edge and confirm login → enter CRM and filter status 已建档 → export and locate the downloaded xlsx in `~/Downloads` → parse and dedup the worklist → dispatch `lqhd-teyi-company-list-agent` for background checks / fit notification / MCP ingestion → write results back to the CRM → reconcile and report.
4. **Non-negotiable guardrails** (restated from the skill): never enter passwords or credentials on any page; if the Edge session has expired, stop and ask the user to log in manually; before any CRM write-back, show the full plan (X → 已背调, Y → 淘汰+无意向, Z → untouched) and proceed only after explicit user confirmation; verify the on-page status after every change and keep a screenshot for failures; never fabricate CRM state or counts that do not reconcile.

If the Qoder browser connection / Edge extension is not set up, stop and give the user the one-time setup instructions from the skill's "One-time Setup (Qoder Browser)" section instead of trying to drive a browser by any other means.
