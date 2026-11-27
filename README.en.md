# ChatGPT Session Sync

English · [简体中文](README.md)

A Windows local native plugin for sharing on-device agent history across your accounts and importing the current account's web conversations into the existing local agent conversation list. No Codex++ or custom launcher is required.

This is an unofficial plugin. It depends on the client's local plugin host, session service, and internal web endpoints. Compatibility with every ChatGPT desktop build is not guaranteed.

## Features

- **Share local history:** detects account changes and updates ownership of normal local agent sessions to the current account. Titles, messages, and archive state are preserved. Database snapshots and original ownership records support pause and restore.
- **Web-to-local pipeline:** downloads conversations, converts visible messages on the current branch, creates resumable local copies through the local service, and verifies their history.
- **Deduplication and updates:** unchanged content is not imported again. Changed web content creates an updated copy, preserving the previous local task and any work continued there.
- **Automatic checks:** enabled by default, with checks after the plugin backend loads, after account changes, and every 15 minutes for the same account. No background work runs while the plugin process is stopped.
- **Native entry:** open “本机会话共享” (Local Session Sharing) in the sidebar for manual sync, automatic-sync controls, pause, and ownership restore.

## Known limitations

**The plugin cannot directly refresh the desktop sidebar's live conversation cache.** Successful import does not guarantee immediate sidebar visibility. Version 1.2.2 requests opening the latest imported conversation through `codex://threads/<id>` after manual sync and provides an explicit open button. The request has protocol-test coverage; acceptance and display in the actual desktop UI have not been fully verified. Background sync does not navigate away from the current page, so sidebar updates still depend on the client.

- Imports visible user and assistant messages on the web conversation's **current branch**. Other branches remain in the raw JSON backup. Hidden context, internal reasoning, and tool calls are not converted into agent instructions.
- Images, audio, and attachments retain available text or references only. Original files and web tool execution state are not restored.
- Imported conversations are independent local copies. Messages added locally are not written back to the web conversation.
- Changes to internal endpoints or OAuth permissions can break synchronization. An API key cannot replace a signed-in ChatGPT account.
- Restoring ownership only restores records captured by this plugin. It does not delete imported sessions or recover ownership changed by other tools before installation.

## Requirements

- Windows and **Node.js 24.13.0 or later**, with `node` available on the desktop client's PATH.
- A Codex CLI with `codex plugin`, and a ChatGPT desktop client that supports local native plugins.
- A compatible `codex app-server` runtime with `thread/fork`, `thread/turns/list`, and related methods. The importer searches standard installation locations for the current Windows user.
- A signed-in ChatGPT account, normally stored in `%USERPROFILE%\.codex\auth.json`. If `CODEX_HOME` is set, that directory is used instead. API-key-only login does not support web history downloads.

Tested with Node.js 24.13.0 and a Windows local session service. Compatibility with every client release has not been verified.

## Installation

**Once enabled, the plugin automatically changes local session ownership and downloads the current account's web history.** Use it only on devices and histories you are authorized to access. Explain this behavior before installing it for someone else.

The repository includes a prebuilt plugin. Installing it does not require npm dependencies or a source build. In PowerShell:

```powershell
git clone https://github.com/kami-sakura171/ChatGPT-Session-sync.git
cd ChatGPT-Session-sync
node --version
codex plugin marketplace add (Get-Location).Path --json
codex plugin add local-history-share@yan-history-local --json
```

Reopen the desktop client after initial installation to load the plugin, then open “本机会话共享” in the sidebar. Subsequent syncs do not require reinstallation. If Node.js was just installed, the client may need to be reopened once to inherit the updated PATH.

Alternatively, extract the ZIP in `dist/` and run the last two installation commands from that directory. The archive contains the native plugin and local marketplace files, with no conversation data.

> These commands do not add a local plugin host to a regular ChatGPT desktop client that lacks one.

## Controls

| Control | Behavior |
| --- | --- |
| 同步网页会话到本机列表 | Downloads, converts, verifies, and imports, then requests opening the latest imported session |
| 开启 / 关闭网页自动同步 | Controls automatic web sync; existing local copies remain |
| 开启并立即同步 | Enables local ownership sharing and runs it immediately |
| 暂停同步 | Pauses ownership processing and automatic web checks; manual web sync remains available |
| 暂停并恢复原归属 | Pauses ownership processing and conditionally restores captured ownership |
| 打开最新导入会话 | Requests opening the local session without downloading it again |

Newly imported tasks use the current Windows user's Desktop as their working directory. Updated web copies receive a “网页更新” suffix without overwriting work in earlier copies.

## Local data and privacy

Default storage is `%LOCALAPPDATA%\ChatGPTLocalHistoryShare`:

```text
ownership.json                     Original and last-written ownership
state_*.sqlite.before-share.sqlite Database snapshot before the first change
control.json                       Options, created when controls are used
cloud/<account-fingerprint>/
  conversations/*.json             Downloaded web JSON snapshots
  manifest.json                    Download manifest
  imports.json                     Web-to-local session mappings
  sync-result.json                 Import results
  pipeline-status.json             Background execution status
```

The plugin reads local login credentials and uses the access token only with conversation endpoints on `https://chatgpt.com`. It does not write tokens into downloaded files. Backups contain private conversation data: do not commit or redistribute them. The repository and distribution archive contain no developer credentials, personal conversations, databases, or backups.

The plugin does not send model-generation requests to replay history and does not delete or edit web conversations.

## Update and uninstall

Update from the project directory:

```powershell
git pull --ff-only
codex plugin add local-history-share@yan-history-local --json
```

Uninstall:

```powershell
codex plugin remove local-history-share@yan-history-local
```

To undo ownership changes, use “暂停并恢复原归属” before uninstalling. Uninstalling does not automatically restore ownership, delete imported tasks, or remove personal backups.

## Build and test

```powershell
npm ci
npm run build
npm test
```

Integration tests require a compatible local session runtime:

```powershell
npm run test:integration
```

Tests use temporary directories and fictional sessions. They do not read real login credentials or call web history endpoints. Integration tests start the local session service without sending model requests.

`src/` contains source, `tests/` contains tests, `plugins/` contains the prebuilt plugin, and `.agents/plugins/marketplace.json` defines the local marketplace. `src/ui-resource.mjs` is generated during the build.

Tests cover ownership changes, pause and restore, pagination and account-switch interruption, active-branch conversion, local import and history restoration, deduplication, updated copies, automatic checks, concurrency locking, and native-link requests. They do not establish that the actual desktop sidebar refreshes immediately.
