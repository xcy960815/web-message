# web-message AI 协作入口

本文件是后续 AI 进入本仓库时的薄入口与规则索引。长期有效的执行规则与稳定知识放在 `.agents/`；`docs/` 是对外发布的 **VitePress 双语文档站**（英文 `/` 与中文 `/zh-CN/`），不是临时草稿目录。

## 先读什么

开始实现或排障前，按任务影响范围建立上下文：

1. 涉及项目结构、模块职责、文档归属或发布产物边界时，读 [project-overview.md](.agents/core/project-overview.md)。
2. 判断改动是否可以直接执行或必须先确认、以及代码精简要求时，读 [decision-gates.md](.agents/core/decision-gates.md)。
3. 运行命令前核对 `package.json` 的真实 `scripts`，按 [verification.md](.agents/core/verification.md) 选择最小充分验证。
4. 涉及 Git 提交、合并、分支或推送时，读 [git-contribution-hygiene.md](.agents/standards/git-contribution-hygiene.md)。
5. 涉及公开 API、导出样式或使用说明时，同步对照 `README.md`、`README.zh-CN.md` 与 `docs/` 对应页面。

## 规则索引

- [project-overview.md](.agents/core/project-overview.md)：项目定位、目录职责、`WebMessage` 运行机制、VitePress 文档站与构建产物说明。
- [decision-gates.md](.agents/core/decision-gates.md)：可直接执行与需确认的边界、规则沉淀模板、精简优先与极简代码洁癖规则。
- [verification.md](.agents/core/verification.md)：真实脚本清单与按风险分级的最小充分验证要求。
- [git-contribution-hygiene.md](.agents/standards/git-contribution-hygiene.md)：固定提交身份、Merge commit 合并规则、AI 尾注禁令、Husky 钩子与网络回退通道。

## 项目事实

- 本项目是一个轻量级浏览器端短消息/Toast 库，对外提供命令式单例 JS API（`WebMessage.getInstance().createMessage(...)`），内部使用 Vue 3 渲染（对等依赖 `vue@^3.2.13`），调用不必写在 Vue 组件内。
- 核心源码仅位于 `src/index.ts`、`src/types.ts`、`src/components/web-message.ts` 与 `src/components/web-message.css`；`src/App.vue` 与 `src/main.ts` 为本地 Demo。
- 具备 SSR 安全早退：无 `window` 或 `document` 时 `createMessage()` 直接返回不碰 DOM。
- 使用 Rollup（`rollup.config.js`）打包产出 `dist/web-message.es.js`、`dist/web-message.umd.js`、`dist/web-message.umd.min.js`、`dist/web-message.css` 与 `types/web-message.d.ts`（不发布 source map 与 CJS）。
- 文档部署位于 `.github/workflows/deploy-docs.yml`（推送 `master` 分支构建并发布 `docs/.vitepress/dist` 到 GitHub Pages）；仓库未配置 npm 自动发布 workflow。

## 默认工作方式

1. 先确认需求属于哪个功能域（单例与挂载、选项归一化、消息栈与高度重排、z-index 计算、悬停暂停/关闭计时、样式、Demo 或文档站）及用户可见行为。
2. 直接定位真实源码（`src/index.ts` → `src/components/web-message.ts` / `src/components/web-message.css` / `src/types.ts`）。
3. 核对上下游边界：`package.json` 的 `exports`（`.`、`./style.css`、`./dist/web-message.css`）、历史类型别名兼容、SSR 早退、UMD 全局名 `WebMessage`、以及文档/Demo 是否受影响。
4. 新增函数或常量前，先用 `rg` 查重，优先复用 `src/components/web-message.ts` 已有方法。
5. 对照 `.agents/core/decision-gates.md` 判断是否需要先提示用户确认。
6. 保持简单直接的模块边界：库导出在 `src/index.ts`，类型在 `src/types.ts`，实现与样式在 `src/components/`。
7. 做最小必要修改，不顺手重构无关代码。
8. 按 `.agents/core/verification.md` 执行最小充分验证（`pnpm run check`、`pnpm run lint` 等），并说明未验证项。
9. 未获用户明确授权不提交、不推送、不合并或改写历史；提交和推送遵守 `.agents/standards/git-contribution-hygiene.md`。

## 代码取舍

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：外部数据（`MessageOption` 与 DOM 宿主环境检查）只在边界校验归一化一次（`checkMessageOptions`），内部消费 `NormalizedMessageOption` 流转，禁止层层重复判断。
- **拒绝提前抽象**：单次使用的逻辑就近内联（至少 2 个长期真实调用方或隔离明确复杂性才抽公共模块），禁止无边界价值的换名/透传包装。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流），能单函数清晰搞定的别硬拆；语义不同路径保持分开，不硬合带开关的函数。
- **严格类型与减法优先**：TS/JS 新代码禁写 `any`（外部/错误边界收窄后消费）；改完默认追求相关代码变少，变多时必须是新的真实业务行为。

## 不要碰的内容

默认不要手工编辑以下生成物、依赖或缓存目录：

- `node_modules/`
- `dist/`
- `public/`
- `docs/.vitepress/cache/`
- `docs/.vitepress/dist/`

`types/web-message.d.ts` 由 `pnpm run build` 生成，仅在有意执行打包更新发布类型声明时变更。严禁在仓库文件、文档或提交说明中写入任何明文密钥或 Token。

## 交付要求

每次交付至少说明：

- 改了什么。
- 为什么这么改。
- 做了哪些验证。
- 没有验证什么或还依赖哪些外部环境。
