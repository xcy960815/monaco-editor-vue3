# Git 贡献与合并规则

本文件约束本仓库的提交身份、commit message、分支合入方式、本地钩子与推送通道。

未获用户明确授权，不主动执行 `git commit`、`git push`、`git merge`、改写历史或修改 Git 配置。授权提交不等于授权推送、合并或历史重写。

## 固定提交身份

本仓库提交身份统一为：

```text
xcy960815 <18763006837@163.com>
```

提交前核查当前身份：

```bash
git config user.name
git config user.email
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

若发现本机或临时身份（如 `opera@macbookpro16.lan`、`Alikaaa` 等），在本仓库修正：

```bash
git config user.name xcy960815
git config user.email 18763006837@163.com
```

## 禁止 AI 协作者尾注

commit 只能归属于项目维护者本人，禁止在 commit message 中出现任何 AI 协作者、生成器或工具尾注：

```text
Co-Authored-By: Claude ...
Co-authored-by: Cursor <cursoragent@cursor.com>
Generated with [Claude Code]...
noreply@anthropic.com
cursoragent@cursor.com
```

推送前可复核待推送提交：

```bash
git log origin/master..HEAD --format='%an <%ae>%n%cn <%ce>%n%B' \
  | rg -n 'Claude|claude|anthropic|Cursor|cursoragent|Co-Authored-By|Co-authored-by|Generated with'
```

检查无输出后再推送。

## 分支与 PR 合并

- 本仓库默认分支为 `master`。
- 后续分支合入 `master` 统一使用 **Merge commit**，保留源分支原始提交与合并节点。
- GitHub PR 选择 **Create a merge commit**（`gh pr merge --merge`），不使用 Squash or Rebase merge。
- 本地合并使用 `git merge --no-ff <分支名>`，即使可快进也保留合并节点。

## 本地 Hook

- `package.json` 的 `prepare` 脚本安装 Husky 9。
- 当前 `.husky/pre-commit` 执行 `pnpm lint-staged`：
  - `*.{js,mjs,cjs,ts,vue}` → `eslint --fix` + `prettier --write`
  - `*.{json,md,css,less,html,yml,yaml}` → `prettier --write`
- 存在 GUI/脚本调用 PATH 缺失时，先确保 `PATH` 包含 `/opt/homebrew/bin:/usr/local/bin`。
- 禁止绕过钩子或擅自修改 `.husky/` 配置；如需调整须先按 `.agents/core/decision-gates.md` 提示用户确认。

## 推送通道与网络回退

当前 `origin` 为 HTTPS：`https://github.com/xcy960815/monaco-editor-vue3.git`。

常规推送：

```bash
git push origin HEAD
```

若遇到 HTTP/2 framing 错误、连接超时或 443 握手抖动，临时回退 HTTP/1.1 重试（不改全局/仓库配置）：

```bash
git -c http.version=HTTP/1.1 push origin HEAD
```

若 HTTPS 持续不可达且本机已配置 SSH 密钥/deploy key，可临时改走 SSH over 443（`ssh.github.com:443`）通道：

```bash
GIT_SSH_COMMAND="ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -o HostName=ssh.github.com -o Port=443" git push git@github.com:xcy960815/monaco-editor-vue3.git HEAD:master
```

仍失败则按网络或认证不可达处理，向用户汇报具体错误，不要盲目重试或写入明文 token。
