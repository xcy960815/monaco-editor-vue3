# vue3-monaco-editor

[English README](./README.md)

- 文档地址：[https://xcy960815.github.io/monaco-editor-vue3/zh-CN/](https://xcy960815.github.io/monaco-editor-vue3/zh-CN/)
- 在线 Demo：[https://xcy960815.github.io/monaco-editor-vue3/zh-CN/guide/demo](https://xcy960815.github.io/monaco-editor-vue3/zh-CN/guide/demo)

`vue3-monaco-editor` 是包了一层 Monaco Editor 的 Vue 3 组件，用来编辑 SQL。

补全包括 SQL 关键字、自定义关键字，以及传入的库、表、字段。`from` 和 `join` 里的表别名可以补全那张表的字段。对等依赖是 `vue@^3.2.13` 和 `monaco-editor@^0.27.0`。

## 功能特性

- 可以全局注册，也可以按组件引入
- 用 `v-model` 读写编辑器内容
- 支持库、表、字段和别名补全
- 可配置宽高、主题和 Monaco 原生选项
- 通过 ref 插入、替换和读取选区
- 内置 TypeScript 类型声明

## 安装

```bash
npm install vue3-monaco-editor monaco-editor -S
```

```bash
pnpm add vue3-monaco-editor monaco-editor
```

## 快速开始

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

样式是单独的文件。要引入 `vue3-monaco-editor/style.css`，否则编辑器没有布局。

`app.use` 会把组件注册成 `MonacoEditor`。局部引入时，从同一个包引入具名导出 `MonacoEditor`。

## CDN / UMD 用法

先加载 Vue 3，再加载一个把 Monaco 挂到全局 `monaco` 的构建。UMD 全局名是 `Vue3MonacoEditor`。插件是默认导出。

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

| 参数                 | 类型                                                 | 默认值 | 说明                                    |
| -------------------- | ---------------------------------------------------- | ------ | --------------------------------------- |
| `modelValue`         | `string`                                             | `''`   | 编辑器文本，也就是 `v-model`            |
| `triggerCharacters`  | `string[]`                                           | `[]`   | 额外触发补全的字符                      |
| `customKeywords`     | `string[]`                                           | `[]`   | 额外的 SQL 关键字                       |
| `databaseOptions`    | `DatabaseOption[]`                                   | `[]`   | 补全用的库、表、字段                    |
| `width`              | `number \| string`                                   | `0`    | 像素或百分比。`0` 使用父元素宽度        |
| `height`             | `number \| string`                                   | `100`  | 像素或百分比                            |
| `monacoEditorOption` | `monaco.editor.IStandaloneEditorConstructionOptions` | `{}`   | Monaco 原生选项，同名字段覆盖组件默认值 |
| `monacoEditorTheme`  | `'vs' \| 'vs-dark' \| 'hc-black'`                    | `'vs'` | 主题                                    |

### 事件

| 事件                | 参数                                         | 说明           |
| ------------------- | -------------------------------------------- | -------------- |
| `update:modelValue` | `string`                                     | 文本变化       |
| `editor-ready`      | `monaco.editor.IStandaloneCodeEditor`        | 编辑器创建完成 |
| `focus`             | —                                            | 获得焦点       |
| `blur`              | —                                            | 失去焦点       |
| `cursor-change`     | `monaco.editor.ICursorPositionChangedEvent`  | 光标移动       |
| `selection-change`  | `monaco.editor.ICursorSelectionChangedEvent` | 选区变化       |

### 方法

通过组件 ref 调用。暴露类型是 `MonacoEditorExpose`。

| 方法                  | 返回值                                        | 说明             |
| --------------------- | --------------------------------------------- | ---------------- |
| `initEditor`          | `void`                                        | 创建编辑器       |
| `resetEditor`         | `void`                                        | 清空内容         |
| `insertText`          | `void`                                        | 在光标处插入     |
| `getSelectedText`     | `string`                                      | 读取选区         |
| `replaceSelectedText` | `boolean`                                     | 替换选区         |
| `replaceText`         | `void`                                        | 替换全部内容     |
| `getEditor`           | `monaco.editor.IStandaloneCodeEditor \| null` | 原始 Monaco 实例 |

`initEditor` 在组件挂载时也会执行。

## 使用说明

- 空格和 `.` 已经会触发补全。`triggerCharacters` 用来再加字符。
- `width: 0` 读取父元素宽度。百分比尺寸会在父元素变化时重新布局。
- `monacoEditorOption` 里的同名字段会覆盖组件默认值。
- Monaco 的 worker 仍来自 `monaco-editor`。这个包不内置编辑器本体。

## 构建产物说明

当前发布包包含：

- `dist/vue3-monaco-editor.es.js`：ESM
- `dist/vue3-monaco-editor.umd.js`：UMD
- `dist/vue3-monaco-editor.umd.min.js`：压缩后的 UMD
- `dist/vue3-monaco-editor.css`：样式
- `types/vue3-monaco-editor.d.ts`：TypeScript 类型声明

## 本地开发

```bash
pnpm install
pnpm run dev
pnpm run check
pnpm run test
pnpm run build
```

## 项目结构

- `src/components/monaco-editor.ts`：编辑器组件
- `src/components/index.ts`：库入口
- `rollup.config.js`：库构建
- `vite.config.mts`：demo

## License

[MIT](./LICENSE)
