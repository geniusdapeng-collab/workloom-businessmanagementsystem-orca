# 全屋智能经营系统 ORCA

面向全屋智能门店的开源经营工作台。从一条残缺的客户线索出发，接续到店体验、现场勘测、点位设计、方案报价、工程验收和售后。店长可以设定目标，安排数字员工岗位的任务，并按业务记录核对进度。

[改造方案](docs/ORCA.md) · [源码基线](https://github.com/geniusdapeng-collab/workloom-BusinessManagementSystem/tree/281d1b523723e48f0425bc9ea11c1c94dd0d48cc) · [Apache-2.0](LICENSE)

## 运行空工作区

使用满足 `package.json` 版本要求的 Node.js。SQLite 工作台的 CLI、浏览器和 MCP 共用本地账本。

```bash
node scripts/business-management.mjs doctor
node scripts/business-management.mjs init
node scripts/business-management.mjs serve
```

浏览器打开 **http://127.0.0.1:9443**，在「门店与产品」登记门店，再从「获客与体验」保存第一条线索。工作区默认是 `local-store/default/live`，本机文件位于 `.business-management-orca/data/live`。在共享电脑、并行工作树或多店使用时，以 `--data-dir`、`--tenant` 和 `--workspace` 为工作区指定独立范围。

执行 `node scripts/business-management.mjs setup --client codex` 配置当前项目的 `business_management_orca` MCP。宿主会话领取和提交任务，消息、付款和设备动作继续通过相应的授权与渠道。报价、签约及现场结果由具有权限的人确认。参见[工作台接入文档](docs/AI-WORKBENCH.md)。

## 三端兼容工作台

用 `.env.example` 配置独立 PostgreSQL。安装锁定依赖后执行 `pnpm db:migrate`，再向当前终端注入 `WORKLOOM_ORCA_OWNER_PASSWORD`，运行 `pnpm orca:owner <工作区识别码> <管理员邮箱> <工作区名称>`。完成后清除初始密码变量。执行 `pnpm preview:all` 启动 PC（4450）、移动（4451）、买家前台（4452）。买家会话由可信接入方签发，后台设置 `SERVICE_C_WORKSPACE_ID` 和独立的 `SERVICE_C_H5_ENTRY_SECRET`，默认前端站点键为 `smart-home-orca`。

SQLite 工作台与 PostgreSQL 三端独立持久化。可按 [Orca 改造方案](docs/ORCA.md) 查阅验收边界及数据责任。

## 验证

在 Orca 打开仓库。原生工作树使用 `orca.yaml` 执行本地环境自检。完整源码验证使用 `pnpm test:business`、`pnpm typecheck`、`pnpm -r --if-present build`、`pnpm product:verify`、`pnpm projections:check`。合成资料可在回归套件的独立沙箱重放。

<!-- CAPABILITIES:BEGIN -->
<!-- 本区块由 scripts/generate-capabilities.mjs 自动生成（2026-12-08），请勿手改；重跑 pnpm capabilities 更新 -->

## 🧩 系统能力速览（自动生成 · 与代码同步）

> 以下为源码目录与入口清单；实际调用及结果状态见能力导览的独立证据字段，未验证项不能作交付承诺。

- 🏠 **全屋智能门店经营（默认入口）**：响应式 AI 经营工作台 · 业务操作契约 ×51 · 宿主模型工作流 ×5 · 数字岗位 ×27 · 行业技能 SOP ×49 · 克隆后工作台配置 · 隔离门店业务回归 · 全屋智能行业背景

继承平台、历史行业与演示资产列在完整能力导览的工程目录中；默认经营入口、门店资料与 AI 岗位使用全屋智能行业包。

> 📖 完整能力导览：[docs/capabilities.auto.md](docs/capabilities.auto.md) ｜ 🤖 AI Agent 入口：[AGENTS.repo.md](AGENTS.repo.md) ｜ 🎯 首启：`pnpm setup --client all` → `pnpm bm init` → `pnpm dev`
<!-- CAPABILITIES:END -->
