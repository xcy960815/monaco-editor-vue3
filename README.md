# vue3-monaco-editor

[![npm](https://img.shields.io/npm/v/vue3-monaco-editor.svg)](https://www.npmjs.com/package/vue3-monaco-editor)
[![License](https://img.shields.io/npm/l/vue3-monaco-editor.svg)](https://github.com/xcy960815/monaco-editor-vue3)
[![npm](https://img.shields.io/npm/dm/vue3-monaco-editor.svg)](https://github.com/xcy960815/monaco-editor-vue3)
[![CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/xcy960815/monaco-editor-vue3/actions)
[![GitHub issues](https://img.shields.io/github/issues/xcy960815/monaco-editor-vue3.svg)](https://github.com/xcy960815/monaco-editor-vue3/issues)
[![GitHub stars](https://img.shields.io/github/stars/xcy960815/monaco-editor-vue3.svg?style=social&label=Stars)](https://github.com/xcy960815/monaco-editor-vue3)
[![GitHub forks](https://img.shields.io/github/forks/xcy960815/monaco-editor-vue3.svg?style=social&label=Fork)](https://github.com/xcy960815/monaco-editor-vue3)

- Documentation: [https://xcy960815.github.io/monaco-editor-vue3/](https://xcy960815.github.io/monaco-editor-vue3/)
- Online Demo: [https://xcy960815.github.io/monaco-editor-vue3/guide/demo](https://xcy960815.github.io/monaco-editor-vue3/guide/demo)
- 中文说明：[README.zh-CN.md](./README.zh-CN.md)

`vue3-monaco-editor` is a Vue 3 component around Monaco Editor for SQL editing.

Completion covers SQL keywords, custom keywords, and the databases, tables, and fields you pass in. `from` and `join` aliases can complete that table's fields. `vue@^3.2.13` and `monaco-editor@^0.27.0` are peer dependencies.

## Features

- Global plugin install, or a named component import
- `v-model` for the editor text
- SQL, database, table, field, and alias completion
- Width, height, theme, and native Monaco options
- Ref methods for insert, selection, and full replacement
- TypeScript declarations included

## Installation

```bash
npm install vue3-monaco-editor monaco-editor -S
```

```bash
pnpm add vue3-monaco-editor monaco-editor
```

## Quick Start

```ts
import { createApp } from 'vue'
import MonacoEditor from 'vue3-monaco-editor'
import 'vue3-monaco-editor/style.css'
import App from './App.vue'

createApp(App).use(MonacoEditor).mount('#app')
```

```vue
<template>
  <MonacoEditor
    v-model="sql"
    :height="320"
    monaco-editor-theme="vs-dark"
    :database-options="databaseOptions"
  />
</template>

<script setup lang="ts">
import { ref } from 'vue'

const sql = ref('select * from users')
const databaseOptions = []
</script>
```

The stylesheet is a separate file. Import `vue3-monaco-editor/style.css`, or the editor has no layout.

`app.use` registers the component as `MonacoEditor`. A local import uses the named export `MonacoEditor` from the same package.

## CDN / UMD Example

Load Vue 3 first, then a build that assigns Monaco to the global `monaco`. The UMD global is `Vue3MonacoEditor`. The plugin is the default export.

```html
<link
  rel="stylesheet"
  href="https://unpkg.com/vue3-monaco-editor/dist/vue3-monaco-editor.css"
/>
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
<script src="https://unpkg.com/vue3-monaco-editor/dist/vue3-monaco-editor.umd.min.js"></script>
<script>
  Vue.createApp({}).use(Vue3MonacoEditor.default).mount('#app')
</script>
```

## API

### Props

| Name                 | Type                                                 | Default | Description                                        |
| -------------------- | ---------------------------------------------------- | ------- | -------------------------------------------------- |
| `modelValue`         | `string`                                             | `''`    | Editor text. This is the `v-model` value.          |
| `triggerCharacters`  | `string[]`                                           | `[]`    | Extra characters that open completion.             |
| `customKeywords`     | `string[]`                                           | `[]`    | Extra SQL keywords.                                |
| `databaseOptions`    | `DatabaseOption[]`                                   | `[]`    | Databases, tables, and fields used for completion. |
| `width`              | `number \| string`                                   | `0`     | Pixels or a percentage. `0` uses the parent width. |
| `height`             | `number \| string`                                   | `100`   | Pixels or a percentage.                            |
| `monacoEditorOption` | `monaco.editor.IStandaloneEditorConstructionOptions` | `{}`    | Native Monaco options, merged over the defaults.   |
| `monacoEditorTheme`  | `'vs' \| 'vs-dark' \| 'hc-black'`                    | `'vs'`  | Monaco theme.                                      |

### Events

| Name                | Payload                                      | Description                   |
| ------------------- | -------------------------------------------- | ----------------------------- |
| `update:modelValue` | `string`                                     | Editor text changed.          |
| `editor-ready`      | `monaco.editor.IStandaloneCodeEditor`        | Fired once the editor exists. |
| `focus`             | —                                            | Editor focused.               |
| `blur`              | —                                            | Editor blurred.               |
| `cursor-change`     | `monaco.editor.ICursorPositionChangedEvent`  | Cursor moved.                 |
| `selection-change`  | `monaco.editor.ICursorSelectionChangedEvent` | Selection changed.            |

### Methods

Call these on the component ref. The exposed type is `MonacoEditorExpose`.

| Name                  | Returns                                       | Description                  |
| --------------------- | --------------------------------------------- | ---------------------------- |
| `initEditor`          | `void`                                        | Creates the editor.          |
| `resetEditor`         | `void`                                        | Clears the text.             |
| `insertText`          | `void`                                        | Inserts text at the cursor.  |
| `getSelectedText`     | `string`                                      | Returns the selection.       |
| `replaceSelectedText` | `boolean`                                     | Replaces the selection.      |
| `replaceText`         | `void`                                        | Replaces the whole document. |
| `getEditor`           | `monaco.editor.IStandaloneCodeEditor \| null` | Raw Monaco instance.         |

`initEditor` also runs on mount.

## Notes

- Space and `.` already trigger completion. `triggerCharacters` adds more.
- `width: 0` reads the parent width. A percentage size relayouts when that parent changes size.
- `monacoEditorOption` overrides the component defaults when the same key is set.
- Monaco workers still come from `monaco-editor`. This package does not bundle the editor itself.

## Build Artifacts

The published package currently includes:

- `dist/vue3-monaco-editor.es.js`: ESM build
- `dist/vue3-monaco-editor.umd.js`: UMD build
- `dist/vue3-monaco-editor.umd.min.js`: minified UMD build
- `dist/vue3-monaco-editor.css`: stylesheet
- `types/vue3-monaco-editor.d.ts`: TypeScript declarations

## Development

```bash
pnpm install
pnpm run dev
pnpm run check
pnpm run test
pnpm run build
```

## Project Structure

- `src/components/monaco-editor.ts`: editor component
- `src/components/index.ts`: library entry
- `rollup.config.js`: library build
- `vite.config.mts`: demo app

## License

[MIT](./LICENSE)
