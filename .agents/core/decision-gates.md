# 决策门槛

本文件是横切规则，适用于 bug 修复、功能调整、样式修改、文档维护与代码审查。

## 可以直接做

确认真实调用链后，以下改动可直接完成并说明影响范围与验证方式：

- 不改变公开 API、消息默认行为或样式类契约的局部 bug 修复。
- 修正 TypeScript 类型问题、ESLint 错误、Prettier 格式或明显的未使用局部变量。
- 调整 `src/App.vue` 本地 Demo 页面文案或示例，不影响库核心逻辑。
- 与已确认行为一致的 `README` / `docs/` 勘误，以及已确认 `.agents/` 规则的措辞微调。

## 必须先提示用户确认

若用户未明确授权，遇到以下情况不要擅自决定；用户已明确要求时，在授权范围内执行并说明影响：

### 公开 API、样式与行为

- 新增、删除、重命名或修改 `MessageOption` 字段、默认值（如 `messageDuration: 2000`、`messagePosition: 'center'`、`messageType: 'info'`）。
- 改变 `WebMessage.getInstance()` / `createMessage()` 的调用方式或删除 `src/types.ts` 中的旧小写类型别名（`messageHoverStop`、`showClose`、`mouseenterEvent`、`mouseleaveEvent`）。
- 改变离场动画时长（`400ms`）、悬停暂停计时逻辑、`z-index` 计算策略或对外 CSS 类名 / `style.css` 导出路径。
- 改变 UMD 全局名 `WebMessage` 或 `globals.vue`。

### 依赖、构建与提交流程

- 修改 `package.json` 的 `exports`、`files`、`peerDependencies`、`devDependencies`、`lint-staged`、`main`/`module`/`style`/`typings`。
- 修改 `rollup.config.js`、`tsconfig.rollup.json`、`eslint.config.mjs`、`.prettierrc.json`、`.husky/pre-commit` 或 `.github/workflows/deploy-docs.yml`。
- 修改版本号、打 tag 或执行 npm 发布。
- 未获授权执行 `git commit`、`git push`、合并分支或改写历史。

### 规则沉淀

发现值得沉淀的新规则时，可按以下模板提出建议。写入 `.agents/` 前需获得用户对该规则的授权；已获批时直接写入。

```text
发现一个可能值得沉淀的新规则：
- 场景：
- 风险：
- 建议规则：
- 建议放入哪个 .agents 文件：
```

## 精简优先规则

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：外部 `MessageOption` 只在 `checkMessageOptions` 边界校验归一化一次，内部以 `NormalizedMessageOption` / `InternalMessage` 流转，禁止层层重复判断。
- **拒绝提前抽象**：单次使用的逻辑就近内联（至少 2 个长期真实调用方或隔离明确复杂性才抽公共模块），禁止无边界价值的换名/透传包装。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流），能单函数清晰搞定的别硬拆；语义不同路径保持分开，不硬合带开关的函数。
- 写新代码前先用 `rg` 查重，优先复用 `src/components/web-message.ts` 已有辅助方法。
- TS/JS 新代码禁写 `any`；外部与错误边界收窄后消费。
- 改完后相关代码默认追求变少；若代码量增加，交付说明须写明新增代码承担的真实业务职责。

## 极简代码洁癖规则

- 新增或修改代码时，主动评估能否通过删除、内联、复用或合并解决，而非增加包装层或新文件。
- 优先删除死代码、无消费方的旧兼容兜底、无效默认值、重复校验以及只调用一次的私有包装函数。
- 保持职责集中：库出口在 `src/index.ts`，类型在 `src/types.ts`，逻辑与样式留在 `src/components/`，不为了形式拆分新建平行文件。
- 方法放错层级时，在可控边界内直接迁移并同步更新导入、引用与类型声明，不保留空壳转发文件。
- 公共 API、关键常量与复杂时机（如 `rAF` 重排、`z-index` 递增错层、离场定时器清理）应写表达真实业务语义的注释/JSDoc。
- 不为了行数更短牺牲可读性、SSR 安全性或定时器清理可靠性。
