# web-message

[![npm](https://img.shields.io/npm/v/web-message.svg)](https://www.npmjs.com/package/web-message)
[![License](https://img.shields.io/npm/l/web-message.svg)](https://github.com/xcy960815/web-message)
[![npm](https://img.shields.io/npm/dm/web-message.svg)](https://github.com/xcy960815/web-message)
[![CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/xcy960815/web-message/actions)
[![GitHub issues](https://img.shields.io/github/issues/xcy960815/web-message.svg)](https://github.com/xcy960815/web-message/issues)
[![GitHub stars](https://img.shields.io/github/stars/xcy960815/web-message.svg?style=social&label=Stars)](https://github.com/xcy960815/web-message)
[![GitHub forks](https://img.shields.io/github/forks/xcy960815/web-message.svg?style=social&label=Fork)](https://github.com/xcy960815/web-message)

- Documentation: [https://xcy960815.github.io/web-message/](https://xcy960815.github.io/web-message/)
- Online Demo: [https://xcy960815.github.io/web-message/guide/demo](https://xcy960815.github.io/web-message/guide/demo)
- 中文说明：[README.zh-CN.md](./README.zh-CN.md)

`web-message` shows a stack of short messages in the browser.

The public API is plain JavaScript. Rendering uses Vue 3, so the page must provide `vue@^3.2.13`. The call does not have to live in a Vue component. `createMessage()` returns immediately when `window` or `document` is missing.

## Features

- Four message types: `info`, `success`, `warning`, `error`
- Three positions: `left`, `center`, `right`
- Auto-dismiss, or `messageDuration: 0` to keep the message up
- Hover can pause the timer
- Optional close button
- Several messages stack and reflow when their heights differ
- TypeScript definitions included

## Installation

```bash
npm install web-message vue -S
```

```bash
pnpm add web-message vue
```

## Quick Start

```ts
import { WebMessage } from 'web-message'
import 'web-message/style.css'

const message = WebMessage.getInstance()

message.createMessage({
  message: 'Saved successfully',
  messageType: 'success',
})
```

The stylesheet is a separate file. Import `web-message/style.css`, or the message has no layout.

## CDN / UMD Example

Load Vue 3 first. The UMD global is `WebMessage`. The class is a named export, so the constructor is `WebMessage.WebMessage`.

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
    message: 'Hello from UMD',
    messageType: 'info',
  })
</script>
```

## API

### `WebMessage.getInstance()`

Returns the singleton message manager.

### `createMessage(options)`

```ts
import type { MessageOption } from 'web-message'
```

| Option             | Type                                          | Default    | Description                                                        |
| ------------------ | --------------------------------------------- | ---------- | ------------------------------------------------------------------ |
| `message`          | `string`                                      | `""`       | Message text                                                       |
| `messageType`      | `"info" \| "success" \| "warning" \| "error"` | `"info"`   | Visual type                                                        |
| `messagePosition`  | `"left" \| "center" \| "right"`               | `"center"` | Horizontal position                                                |
| `messageDuration`  | `number`                                      | `2000`     | Auto-dismiss delay, in milliseconds. `0` keeps the message visible |
| `messageHoverStop` | `boolean`                                     | `false`    | Pause the timer while the pointer is over the message              |
| `showClose`        | `boolean`                                     | `false`    | Show a close button                                                |
| `mouseenterEvent`  | `EventListener`                               | —          | Called when the pointer enters the message                         |
| `mouseleaveEvent`  | `EventListener`                               | —          | Called when the pointer leaves the message                         |

## Notes

- `messageDuration: 0` does not start a timer. The close button is the built-in way to remove it, and that button renders only when `showClose` is true.
- With `messageHoverStop`, entering the message clears the timer. Leaving starts it again for the full duration.
- Messages stack from the top. A later message sits below the ones still visible, and the stack reflows when heights differ.
- The leave animation lasts 400ms, then the message is removed.
- On the server, `createMessage()` returns without touching the DOM.

## Build Artifacts

The published package currently includes:

- `dist/web-message.es.js`: ESM build for modern bundlers
- `dist/web-message.umd.js`: UMD build for script-tag or legacy integration
- `dist/web-message.umd.min.js`: minified UMD build
- `dist/web-message.css`: stylesheet
- `types/web-message.d.ts`: TypeScript declarations

Source maps and CommonJS output are intentionally not published.

## Development

```bash
pnpm install
pnpm run dev
pnpm run check
pnpm run build
```

## Project Structure

- `src/components/web-message.ts`: message logic and renderer
- `src/components/web-message.css`: component styles
- `src/index.ts`: library entry
- `src/App.vue`: local demo playground
- `rollup.config.js`: library build
- `vite.config.mts`: demo app

## License

[MIT](./LICENSE)
