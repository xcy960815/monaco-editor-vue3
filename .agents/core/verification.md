# 验证规则

验证命令均取自 `package.json` 实际 scripts，按改动风险选择最小充分路径；通过且无未解决风险时停止扩展。

## 可用命令（以 `package.json` 为准）

| 命令                | 作用                                             |
| ------------------- | ------------------------------------------------ |
| `pnpm dev`          | 启动 Vite 本地 Demo（`serve` 为同义别名）        |
| `pnpm check`        | 运行 `vue-tsc --noEmit` 类型检查                 |
| `pnpm test`         | 运行 `vitest run`（`tests/*.spec.ts`，纯 Node）  |
| `pnpm test:watch`   | Vitest 监听模式                                  |
| `pnpm lint`         | 运行 `eslint .`                                  |
| `pnpm lint:fix`     | 运行 `eslint . --fix`                            |
| `pnpm format`       | 运行 `prettier --write .`                        |
| `pnpm format:check` | 运行 `prettier --check .`                        |
| `pnpm build`        | 运行 `rollup -c`，重建 `dist/` 与 `types/`       |
| `pnpm docs:dev`     | 启动 VitePress 文档站本地预览                    |
| `pnpm docs:build`   | 构建 VitePress 文档站至 `docs/.vitepress/dist/`  |
| `pnpm docs:preview` | 预览已构建的文档站                               |
| `pnpm preview`      | 预览 Vite Demo（仅在已生成 Vite 构建产物后使用） |

环境要求：pnpm，Node `>=18`（GitHub Pages CI 使用 pnpm 10 + Node 24）。

## 按改动风险分级验证

### 仅改文档 / `.agents/` 规则

- 运行 `pnpm format:check` 或仅检查目标文件格式，确认相对 Markdown 链接有效、无死链。
- 核对 `git status --short`，确认未误改业务源码或生成物。

### 修改 `docs/` VitePress 对外文档站或导航配置

```sh
pnpm docs:build
```

确保中英文路径、链接与 `base: '/monaco-editor-vue3/'` 下构建通过。

### 修改组件源码（`src/components/`）或补全逻辑

```sh
pnpm test
pnpm check
pnpm lint
```

- 新增或修改 SQL 补全规则时，在 `tests/snippets.spec.ts` 补齐对应回归测试；保持 Monaco 依赖通过 `tests/stubs/` 隔离。
- 变更仅限纯 TS 逻辑且已有单测覆盖时，无需额外启动浏览器。

### 修改公开导出、类型声明、样式提取、Rollup 配置或依赖

```sh
pnpm test
pnpm check
pnpm lint
pnpm build
```

确认 `dist/`（ESM/UMD/压缩 UMD/CSS）与 `types/vue3-monaco-editor.d.ts` 正常生成；切勿手动编辑这些生成物。

## 现有单测覆盖范围

`tests/snippets.spec.ts` 通过 `tests/stubs/` 在 Node 环境回归以下行为：

- `from` / `join` 上下文提示数据库名
- `databaseName.` 仅提示该库下的表及注释
- `alias.` 提示对应别名表的字段、注释与类型
- 无别名时支持 `tableName.` 字段补全
- `select` 等子句提示所有已知字段
- 自定义关键字出现在默认关键字提示中
- `;` 分隔的多语句间表别名不泄漏
- 反引号（`` ` ``）与大小写不同的标识符正确归一化

## 手工回归清单（浏览器环境）

组件级 DOM 测试尚未配置；涉及 `src/components/monaco-editor.ts` 交互改动时，通过 `pnpm dev` 打开 `src/App.vue` 手工确认（未实际执行的项必须在交付中标注）：

- 编辑器挂载无控制台报错
- 编辑内容时 `v-model` 正常更新
- `resetEditor()` 可清空内容
- 改变 `width` / `height` 时 Monaco 重新布局
- 改变 `monacoEditorTheme` 时主题切换生效
- `editor-ready`、`focus`、`blur`、`cursor-change`、`selection-change` 事件正常触发
- `getEditor()` 返回存活的 Monaco 实例

## 交付说明清单

最终交付至少包含：

- 改了什么
- 为什么这么改
- 验证了什么（列出实际运行并观察结果的命令）
- 未验证什么或依赖哪些外部环境（如浏览器交互、宿主 Monaco worker 配置）
