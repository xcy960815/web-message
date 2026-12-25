# 验证规则

按改动风险选择最小充分验证，验证通过且无未解决风险时停止扩展。以下仅列出 `package.json` 中真实存在的脚本。

## 真实脚本清单

| 脚本                              | 实际命令                 | 用途                                           |
| --------------------------------- | ------------------------ | ---------------------------------------------- |
| `pnpm run check`                  | `vue-tsc --noEmit`       | 全量 Vue + TS 类型检查                         |
| `pnpm run lint`                   | `eslint .`               | ESLint 静态检查                                |
| `pnpm run lint:fix`               | `eslint . --fix`         | ESLint 自动修复                                |
| `pnpm run format:check`           | `prettier --check .`     | Prettier 格式检查                              |
| `pnpm run format`                 | `prettier --write .`     | 全仓格式化（小改动避免默认执行）               |
| `pnpm run build`                  | `rollup -c`              | 清理并重建 `dist/` 与 `types/web-message.d.ts` |
| `pnpm run docs:build`             | `vitepress build docs`   | 构建 VitePress 文档站                          |
| `pnpm run dev` / `pnpm run serve` | `vite`                   | 启动本地 Demo 开发服务器                       |
| `pnpm run preview`                | `vite preview`           | 预览本地 Demo                                  |
| `pnpm run docs:dev`               | `vitepress dev docs`     | 启动 VitePress 文档站本地预览                  |
| `pnpm run docs:preview`           | `vitepress preview docs` | 预览已构建的文档站                             |

说明：本仓库当前**没有**自动化单元测试脚本（无 Vitest / Jest）。

## 按改动风险分级验证

- **仅修改文档（`AGENTS.md`、`.agents/`、`docs/`、`README*.md`）**：
  - 核对文件列表、相对链接有效性、`git status --short`。
  - 若修改了 `docs/` 页面或 VitePress 配置，补充运行 `pnpm run docs:build`。
- **局部 `src/` 逻辑或样式修复**：
  - 运行 `pnpm run check` 与 `pnpm run lint`。
  - 如需核对格式，限定文件运行 `pnpm exec prettier --check <files>`（或 `pnpm run format:check`）。
- **公开 API、导出类型、`src/types.ts`、`rollup.config.js` 或样式打包变更**：
  - 运行 `pnpm run check`、`pnpm run lint`、`pnpm run build`。
  - 注意：`pnpm run build` 会重写 `dist/`（gitignored）与 `types/web-message.d.ts`（受版本控制），交付时说明产物变化。
- **真实浏览器与 SSR 验证**：
  - 由于无单测，涉及多条消息高度重排、悬停暂停、`showClose`、进出场动画、高 `z-index` 页面覆盖或 SSR 环境时，说明手工验证路径或明确标注未在真实浏览器/SSR 环境验证。

## 交付说明清单

最终回复至少包含：

- 改了什么。
- 为什么这么改。
- 做了哪些验证（列出实际执行的命令与结果）。
- 没有验证什么或还依赖哪些外部环境（如真实浏览器、SSR、无自动化单测）。
