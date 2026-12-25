# 项目概览与架构边界

## 项目定位与包形态

`vue3-monaco-editor`（仓库名 `monaco-editor-vue3`）是面向 SQL 编辑的轻量 Vue 3 组件库，封装 Monaco Editor 并提供：

- 带完整 TypeScript 类型的 `MonacoEditor` Vue 3 组件
- 支持 `app.use(...)` 的默认插件导出（全局注册名默认 `MonacoEditor`）
- `v-model` 双向绑定（`modelValue` / `update:modelValue`）
- 主题、宽高自适应、原生 Monaco 配置透传
- 内置 SQL 关键字、自定义关键字、数据库、表、字段与表别名推断补全
- ESM、UMD、压缩 UMD、CSS 与打包后的 `.d.ts` 类型声明产物

`package.json` 关键字段：

- 包名：`vue3-monaco-editor`
- `main`：`dist/vue3-monaco-editor.umd.js`
- `module`：`dist/vue3-monaco-editor.es.js`
- `style` / 导出 `./style.css`：`dist/vue3-monaco-editor.css`
- `types`：`types/vue3-monaco-editor.d.ts`
- `files`：`dist`、`types`、`README.md`、`README.zh-CN.md`、`LICENSE`
- `peerDependencies`：`vue@^3.2.13`、`monaco-editor@^0.27.0`（构建时保持 external，不打入库产物）

关联姊妹仓库：Vue 2.7 版本位于本机 `/Users/opera/Documents/my-repositories/monaco-editor-vue2`。

## 目录地图

- `src/components/`：组件库源码目录。
  - `index.ts`：Rollup 打包入口，导出 `MonacoEditor`、默认插件、`MonacoEditorProps`、`MonacoEditorExpose`、`MonacoEditorComponent`，并重导出 `types.ts` 公共类型。
  - `monaco-editor.ts`：Vue 3 组件实现（`defineComponent`）、Props/Emits/Watchers/Expose 与 Monaco 生命周期。
  - `snippets.ts`：`SqlSnippets` SQL 补全引擎。
  - `types.ts`：公共与内部 TypeScript 类型定义。
  - `monaco-editor.css`：组件样式，构建后提取为 `dist/vue3-monaco-editor.css`（消费方导入 `vue3-monaco-editor/style.css`）。
- `src/App.vue`、`src/main.ts`、`index.html`：本地 Vite Demo 应用（`pnpm dev` / `pnpm serve`）。
- `tests/`：Vitest 单元测试目录（`tests/snippets.spec.ts` 与 `tests/stubs/`）。
- `docs/`：**VitePress 中英双语对外文档站**（见下方「文档归属规则」）。
- `rollup.config.js`：实际库构建配置（`pnpm build` 使用），负责清理/重建 `dist/` 与 `types/`，并在 `dist/temp/` 中转生成后合并声明。
- `vite.config.mts`：本地 Demo 的 Vite 配置（当前 `package.json` 的 `build` 脚本使用 Rollup 而非 Vite）。
- `vitest.config.ts`：Vitest 配置，通过 alias 将 Monaco 相关导入指向 `tests/stubs/`。
- `.github/workflows/deploy-docs.yml`：`master` 分支推送后自动构建并部署 GitHub Pages 文档站。

## 架构与数据流

### 组件生命周期（`src/components/monaco-editor.ts`）

核心 refs：`monacoEditorDom`（容器 DOM）、`monacoEditor`（`IStandaloneCodeEditor` 实例）、`completionItemProvider`（可释放的 SQL 补全提供器）、`sqlSnippets`（`SqlSnippets` 实例）。

1. `onMounted` 后在 `nextTick()` 中调用 `initEditor()`。
2. `initEditor()` 创建 `SqlSnippets`、注册 SQL 补全提供器、创建 Monaco 实例、执行布局并监听内容变化与编辑器事件。
3. 内容变更触发 `update:modelValue`；焦点/光标/选区/就绪分别触发 `focus`、`blur`、`cursor-change`、`selection-change`、`editor-ready`。
4. `onUnmounted` 时释放补全提供器与 Monaco 实例。

### 公共 Props、Watchers 与 Expose

主要 Props：

- `modelValue`：初始内容与 `v-model` 绑定值。
- `triggerCharacters`：额外补全触发字符（空格与 `.` 始终包含）。
- `customKeywords`：自定义 SQL 关键字。
- `databaseOptions`：库/表/字段元数据数组。
- `width` / `height`：尺寸输入（`width: 0` 回退至父容器宽度）。
- `monacoEditorOption`：原生 Monaco 配置，覆盖默认值（`value`、`language`、`theme` 保留组件显式覆盖行为）。
- `monacoEditorTheme`：主题值（`ThemeType`）。

Watchers：

- `modelValue`：仅在编辑器未聚焦且值不同时更新内容。
- `[height, width]`：重新执行布局。
- `monacoEditorTheme`：调用 `monaco.editor.setTheme`。
- `[customKeywords, databaseOptions]`：深度监听并热更新现有 `SqlSnippets` 实例。

Expose 方法（以 `src/components/index.ts` 中 `MonacoEditorExpose` 为准）：

- `initEditor()`
- `resetEditor()`
- `insertText(text: string)`
- `getSelectedText()`
- `replaceSelectedText(text: string)`
- `replaceText(text: string)`
- `getEditor()`

默认编辑器配置（`createDefaultEditorOption()`）：`language: 'sql'`、`theme: props.monacoEditorTheme`、开启触发字符补全、关闭 minimap/folding/context menu、设置默认字体与行高。

### SQL 补全引擎（`src/components/snippets.ts`）

输入为 `customKeywords` 与 `databaseOptions`；内置来源为 `monaco-editor/esm/vs/basic-languages/sql/sql.js` 的关键字、操作符与内置函数。

补全策略与排序优先级（`SortText`）：

- `databaseName.` → 该库下的表（`0`: database）
- `alias.` → 推断出的表别名对应字段（`1`: table）
- `from` / `join` 上下文 → 库名列表
- `select` / `where` / `and` / `or` / `on` / `group by` / `order by` 等子句 → 字段（`2`: column）
- 默认兜底 → 库、表与关键字（`3`: keyword）

### 公共类型（`src/components/types.ts`）

- `DatabaseOption`、`TableOption`、`FieldOption`、`ThemeType`、`SuggestOption`、`SortText`、`Monaco`。
- 修改上述类型后，需同步文档并通过 `pnpm build` 重新生成 `types/vue3-monaco-editor.d.ts`。

## 扩展点

- 新增 Props / Expose / Emits：在 `monaco-editor.ts` 实现，并同步更新 `index.ts` 的 `MonacoEditorProps` / `MonacoEditorExpose`。
- 新增 SQL 补全规则：在 `SqlSnippets.provideCompletionItems` 中扩展，并补 `tests/snippets.spec.ts` 用例。
- 新增元数据字段：在 `types.ts` 添加字段，更新 `snippets.ts`、中英文 README 与 `docs/`。
- 调整默认编辑器选项：在 `createDefaultEditorOption` 中修改。

保持边界清晰：Monaco 专属逻辑留在 `monaco-editor.ts`，SQL 解析与补全留在 `snippets.ts`。

## 构建产物与 external

`rollup.config.js` 以 `src/components/index.ts` 为入口，external 列表为：

- `vue`
- `monaco-editor`
- `monaco-editor/esm/vs/basic-languages/sql/sql.js`
- `monaco-editor/esm/vs/editor/contrib/find/findController`
- `monaco-editor/esm/vs/editor/contrib/hover/hover`

输出 ESM、UMD、压缩 UMD、CSS 与打包后的声明文件；构建开始会清理并重建 `dist/`、`types/` 与临时目录 `dist/temp/`。

## 文档归属规则

本项目明确区分 `.agents/` 与 `docs/` 两类目录：

- **`.agents/`**：长期有效的 AI 协作规则、架构边界、验证清单与 Git 规范，以“执行时需要知道什么”为中心，结论优先。
- **`docs/`**：**VitePress 中英双语对外文档站**，属于面向外部使用者的正式源码资产（GitHub Pages 部署源，配置 `docs/.vitepress/config.mts`，`base: '/monaco-editor-vue3/'`），**绝不是临时草稿或归档目录**。
  - 英文站点：`docs/index.md`、`docs/guide/*.md`
  - 简体中文站点：`docs/zh-CN/index.md`、`docs/zh-CN/guide/*.md`
  - 变更公共 API、Props、事件或使用示例时，需同步更新 `README.md`、`README.zh-CN.md` 及中英文 `docs/` 对应页面。
- **生成物目录**：`docs/.vitepress/dist/` 与 `docs/.vitepress/cache/` 为 VitePress 构建产物/缓存，禁止手工编辑。
- 阶段性调试草稿不要混入 `docs/`，也不要在 `.agents/` 中堆砌一次性排查过程。
