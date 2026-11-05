# web-message

[English README](./README.md)

- 文档地址：[https://xcy960815.github.io/web-message/](https://xcy960815.github.io/web-message/)
- 在线 Demo：[https://xcy960815.github.io/web-message/guide/demo](https://xcy960815.github.io/web-message/guide/demo)

`web-message` 在浏览器里显示一组短消息。

对外是普通 JavaScript API。渲染使用 Vue 3，所以页面要提供 `vue@^3.2.13`。调用本身不必写在 Vue 组件里。没有 `window` 或 `document` 时，`createMessage()` 会直接返回。

## 功能特性

- 四种类型：`info`、`success`、`warning`、`error`
- 三种位置：`left`、`center`、`right`
- 可以自动消失，也可以用 `messageDuration: 0` 一直留着
- 悬停可以暂停计时
- 可选关闭按钮
- 多条消息会按高度重新排列
- 内置 TypeScript 类型声明

## 安装

```bash
npm install web-message vue -S
```

```bash
pnpm add web-message vue
```

## 快速开始

```ts
import { WebMessage } from 'web-message'
import 'web-message/style.css'

const message = WebMessage.getInstance()

message.createMessage({
  message: '保存成功',
  messageType: 'success',
})
```

样式是单独的文件。要引入 `web-message/style.css`，否则消息没有布局。

## CDN / UMD 用法

先加载 Vue 3。UMD 全局名是 `WebMessage`。类是具名导出，所以构造函数是 `WebMessage.WebMessage`。

```html
<link
  rel="stylesheet"
  href="https://unpkg.com/web-message/dist/web-message.css"
/>
<script src="https://unpkg.com/vue@3/dist/vue.global.prod.js"></script>
<script src="https://unpkg.com/web-message/dist/web-message.umd.min.js"></script>
<script>
  const message = WebMessage.WebMessage.getInstance()

  message.createMessage({
    message: '来自 UMD',
    messageType: 'info',
  })
</script>
```

## API

### `WebMessage.getInstance()`

返回单例消息管理器。

### `createMessage(options)`

```ts
import type { MessageOption } from 'web-message'
```

| 参数               | 类型                                          | 默认值     | 说明                               |
| ------------------ | --------------------------------------------- | ---------- | ---------------------------------- |
| `message`          | `string`                                      | `""`       | 消息文字                           |
| `messageType`      | `"info" \| "success" \| "warning" \| "error"` | `"info"`   | 类型                               |
| `messagePosition`  | `"left" \| "center" \| "right"`               | `"center"` | 水平位置                           |
| `messageDuration`  | `number`                                      | `2000`     | 自动关闭的毫秒数。`0` 表示一直显示 |
| `messageHoverStop` | `boolean`                                     | `false`    | 指针停在消息上时暂停计时           |
| `showClose`        | `boolean`                                     | `false`    | 显示关闭按钮                       |
| `mouseenterEvent`  | `EventListener`                               | —          | 指针进入消息时调用                 |
| `mouseleaveEvent`  | `EventListener`                               | —          | 指针离开消息时调用                 |

## 使用说明

- `messageDuration: 0` 不会启动计时器。内置关闭方式是关闭按钮，而按钮只在 `showClose` 为 true 时渲染。
- `messageHoverStop` 为 true 时，指针进入会清掉计时器，离开后按完整时长重新计时。
- 消息从顶部往下排。后面的消息排在还在显示的消息下面，高度变化时会重新排列。
- 离场动画是 400ms，然后这条消息被移除。
- 在服务端，`createMessage()` 不会碰 DOM。

## 构建产物说明

当前发布包包含：

- `dist/web-message.es.js`：ESM
- `dist/web-message.umd.js`：UMD
- `dist/web-message.umd.min.js`：压缩后的 UMD
- `dist/web-message.css`：样式
- `types/web-message.d.ts`：TypeScript 类型声明

不发布 source map 和 CommonJS。

## 本地开发

```bash
pnpm install
pnpm run dev
pnpm run check
pnpm run build
```

## 项目结构

- `src/components/web-message.ts`：消息逻辑和渲染
- `src/components/web-message.css`：样式
- `src/index.ts`：库入口
- `src/App.vue`：本地 demo
- `rollup.config.js`：库构建
- `vite.config.mts`：demo

## License

[MIT](./LICENSE)
