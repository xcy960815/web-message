# 项目概览与文档归属

## 项目定位

`web-message` 是一个轻量级浏览器端短消息 / Toast 提示库，提供命令式单例 JS API，内部使用 Vue 3 渲染消息队列。

- 包名：`web-message`（MIT，对等依赖 `vue@^3.2.13`）
- 入口文件：`src/index.ts`（具名导出 `WebMessage` 及相关类型）
- 样式导出：`web-message/style.css`（指向 `dist/web-message.css`）
- 文档站：`https://xcy960815.github.io/web-message/`

## 目录职责

```text
src/
├── index.ts                      # 包入口与公共类型导出
├── types.ts                      # MessageOption / NormalizedMessageOption / InternalMessage 与兼容别名
├── components/
│   ├── web-message.ts            # WebMessage 单例类与内部 MessageContainer 组件
│   └── web-message.css           # 消息布局、类型主题与进出场动画样式
├── main.ts                       # 本地 Vite Demo 入口
└── App.vue                       # 本地 Demo 演示页面

docs/                             # 对外发布的 VitePress 双语文档站（非临时材料目录）
types/                            # Rollup 生成的包级类型声明（web-message.d.ts）
rollup.config.js                  # ESM/UMD/minified UMD/CSS/DTS 打包配置
.github/workflows/deploy-docs.yml # 推送 master 分支部署 GitHub Pages
```

## 关键实现与构建事实

- **行为约定**：默认 `messageType: 'info'`、`messagePosition: 'center'`、`messageDuration: 2000`（`0` 不自动关闭，仅当 `showClose: true` 渲染关闭按钮）、离场动画 `400ms` 后从数组移除并触发重排。
- **SSR 安全**：构造函数、`createMessage()`、`getMaxZIndex()` 与 `scheduleReflow()` 均对 `window` / `document` 缺失做了早退保护。
- **兼容类型别名**：`src/types.ts` 保留了小写旧别名 `messageHoverStop`、`showClose`、`mouseenterEvent`、`mouseleaveEvent`，改动或移除前须先确认。
- **UMD 全局约定**：`rollup.config.js` 中 `external: ['vue']`、`globals: { vue: 'Vue' }`，UMD 全局名为 `WebMessage`（构造函数为 `WebMessage.WebMessage`）。
- **构建与发布**：`pnpm run build` 直接清空并重建 `dist/` 与 `types/`（不发布 source map 与 CJS）；当前无 npm 自动发布 workflow。
- **测试现状**：本仓库当前**未配置**自动化单元测试框架（无 Vitest / Jest）。

## 文档归属规则

本项目将文档分为两类：

- **`.agents/`**：长期有效、指导 AI 与维护者实现、排障、review 的执行规则与稳定架构边界（结论优先，不堆过程记录）。
- **`docs/`**：对外发布的 **VitePress 双语文档站**（英文 `docs/index.md`、`docs/guide/`；中文 `docs/zh-CN/`；配置在 `docs/.vitepress/config.mts`），通过 `.github/workflows/deploy-docs.yml` 部署至 GitHub Pages。`docs/` 是正式产品文档资产，**绝不能当作临时草稿或归档目录清理**。

维护规则：

1. 长期协作约束、验证要求、模块边界写入 `.agents/`。
2. 公开 API、样式引入方式或行为说明变更时，同步更新 `docs/`（中英文）与 `README.md` / `README.zh-CN.md`。
3. 不要把临时排障草稿或一次性过程笔记提交到 `docs/`。
