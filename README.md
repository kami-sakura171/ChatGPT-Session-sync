# ChatGPT Session Sync

[English](README.en.md) · 简体中文

一个 Windows 本地原生插件：跨账号共享本机智能体历史，并把当前账号的网页会话导入原有本机智能体会话列表。无需 Codex++ 或专用启动器。

这是非官方插件，依赖客户端的本地插件功能、会话服务和网页内部接口，不保证兼容所有 ChatGPT 桌面版本。

## 功能

- **本机会话共享**：检测登录账号变化，将正常本机智能体会话的归属同步到当前账号，保留标题、正文和归档状态。修改前保存数据库快照及原归属映射，支持暂停和恢复。
- **网页到本机完整同步**：拉取网页会话，转换当前分支的可见消息，通过本地服务创建可继续对话的本机副本，并核验历史。
- **去重与更新**：内容不变时不重复创建。网页内容更新时创建更新副本，保留原本机任务和后续工作。
- **自动检查**：默认开启，在插件加载后、账号切换后检查，同一账号每 15 分钟检查一次。插件进程未运行时不执行后台同步。
- **原生入口**：左侧栏「本机会话共享」可手动同步、控制自动同步、暂停共享和恢复归属。

## 已知限制

**当前版本不能直接刷新正在打开的侧栏缓存。** 导入成功不等于侧栏立即显示。1.2.2 在手动同步完成后，通过 `codex://threads/<id>` 请求客户端打开最新导入会话，也提供单独的打开按钮。请求通过了协议测试，真实客户端的链接接受和显示结果尚未完整验证。后台同步不会跳转页面，侧栏更新仍取决于客户端。

- 导入网页**当前分支**的可见用户和助手消息。其他分支保留在原始 JSON 中；隐藏上下文、内部推理及工具调用不会转换成智能体指令。
- 图片、音频和附件仅保留可用文字或引用，不下载原文件，不恢复网页工具执行现场。
- 导入后是独立的本机副本。本机新增消息不会回写网页端。
- 网页内部接口或 OAuth 权限变化可能使同步失效。普通 API Key 无法替代 ChatGPT 登录。
- 恢复原归属只恢复本插件记录的修改，不删除导入会话，不能还原安装前被其他工具修改的归属。

## 环境要求

- Windows；Node.js **24.13.0 或以上**，`node` 在客户端可用的 PATH 中。
- 支持 `codex plugin` 的 Codex CLI，以及支持本地原生插件的 ChatGPT 桌面客户端。
- 兼容的 `codex app-server` 运行组件，提供 `thread/fork`、`thread/turns/list` 等接口。导入器查找当前 Windows 用户的标准安装位置。
- 已登录 ChatGPT 账号，登录文件默认位于 `%USERPROFILE%\.codex\auth.json`。设置 `CODEX_HOME` 时改用该目录。仅 API Key 登录不支持网页同步。

已在 Node.js 24.13.0 和 Windows 本地会话服务上测试；未对所有客户端版本进行兼容性验证。

## 安装

**启用后默认会修改本机会话归属，并下载当前账号网页历史。** 仅在你有权访问这些会话的设备上使用。给他人安装前，请让对方了解这一行为。

仓库包含已构建的插件，使用时无需安装 npm 依赖或重新构建。PowerShell：

```powershell
git clone https://github.com/kami-sakura171/ChatGPT-Session-sync.git
cd ChatGPT-Session-sync
node --version
codex plugin marketplace add (Get-Location).Path --json
codex plugin add local-history-share@yan-history-local --json
```

首次安装后正常重开客户端，使插件加载，在左侧栏打开「本机会话共享」。后续同步不需要重新安装。如果刚安装 Node.js，客户端可能需要重开一次继承新的 PATH。

也可下载 `dist/` 内的 ZIP，解压后在该目录执行最后两条安装命令。分发包包含本地 marketplace 和原生插件，不包含会话数据。

> 普通 ChatGPT 桌面版本若没有本地插件宿主，本安装方式不会为它补上这一功能。

## 使用

| 操作 | 行为 |
| --- | --- |
| 同步网页会话到本机列表 | 拉取、转换、核验和入列，完成后请求打开最新导入项 |
| 开启 / 关闭网页自动同步 | 控制网页自动同步，不影响已有副本 |
| 开启并立即同步 | 开启本机归属共享并立即处理 |
| 暂停同步 | 暂停归属处理和自动网页检查；仍可手动同步网页 |
| 暂停并恢复原归属 | 暂停归属处理，有条件地恢复记录的原归属 |
| 打开最新导入会话 | 请求客户端打开对应本机会话，不重新下载 |

新导入任务默认使用当前用户的桌面作为工作目录。网页更新副本的标题带「网页更新」，不会覆盖旧副本中的工作。

## 数据和隐私

默认数据目录为 `%LOCALAPPDATA%\ChatGPTLocalHistoryShare`：

```text
ownership.json                     原归属及最后写入的归属
state_*.sqlite.before-share.sqlite  首次修改前的数据库快照
control.json                       本机控制选项，操作后创建
cloud/<账号指纹>/
  conversations/*.json             网页 JSON 快照
  manifest.json                    下载清单
  imports.json                     网页到本机会话的对应关系
  sync-result.json                 导入结果
  pipeline-status.json             后台状态
```

插件读取本机登录凭据，访问令牌仅用于 `https://chatgpt.com` 会话接口，不写入下载文件。备份包含私人会话信息，请勿提交到 GitHub 或随安装包转发。仓库和分发包不包含开发者账号凭据、私人会话、数据库或备份。

插件不会通过模型生成来重放历史，不会删除或修改网页会话。

## 更新和卸载

在项目目录更新：

```powershell
git pull --ff-only
codex plugin add local-history-share@yan-history-local --json
```

卸载：

```powershell
codex plugin remove local-history-share@yan-history-local
```

如需撤销归属修改，先执行「暂停并恢复原归属」，再卸载。卸载不自动恢复归属、删除导入任务或清理个人备份。

## 构建与测试

```powershell
npm ci
npm run build
npm test
```

以下集成测试需要已安装兼容的本地会话服务：

```powershell
npm run test:integration
```

测试使用临时目录和虚构会话，不读取真实登录凭据，不调用网页历史接口。集成测试启动本地会话服务，但不发送模型请求。

`src/` 是源码，`tests/` 是测试，`plugins/` 是已构建插件，`.agents/plugins/marketplace.json` 定义本地 marketplace。`src/ui-resource.mjs` 在构建时生成。

验证覆盖归属同步、暂停和恢复，网页分页与账号切换中断，当前分支转换，本地服务入列及历史恢复，去重、更新副本、自动检查、并发锁和原生链接请求。它不能替代真实客户端侧栏显示验证。
