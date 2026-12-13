# pi-ssh-tools

**简体中文** | [English](README.en.md)

为 [Pi](https://github.com/earendil-works/pi) 提供显式 SSH 远程工具集：按需通过 `/ssh` 接入远程主机，保留本机 `read`/`write`/`edit`/`bash` 不动，同时为模型追加独立的远程工具（`ssh_read`、`ssh_write`、`ssh_edit`、`ssh_bash`），并让终端中手动输入的 `!` / `!!` 自动跟随当前远程主机。

> 🔗 本插件已收录于 [**pi-share**](https://github.com/Echokovo/pi-share)（一套轻量、低成本的 Pi 配置方案）。

> 本仓库是从 [Can Celik](https://github.com/ogulcancelik) 的 [`pi-extensions`](https://github.com/ogulcancelik/pi-extensions) monorepo 拆出并独立维护的 Fork，完整保留 MIT 许可与原作者版权（见 [许可与演进](#许可与演进)）。

## 效果预览

**`/ssh` 交互式主机选择（读取 `~/.ssh/config`）与活动会话状态栏**：

![/ssh 主机选择器与活动状态展示](docs/assets/ssh-picker.png)

**原生 Pi 工具渲染框**：`ssh_read` 显示行号范围标题，`ssh_edit` 绘制原生 diff 框并支持流式预览，`ssh_bash` 保持与内置 `bash` 一致的折叠与耗时展示：

![ssh_read、ssh_edit 与 ssh_bash 原生工具行渲染效果](docs/assets/ssh-tools-preview.png)

## 安装

```bash
pi install git:github.com/Echokovo/pi-ssh-tools
```

或手动添加到 `~/.pi/agent/settings.json`：

```json
{
  "packages": ["git:github.com/Echokovo/pi-ssh-tools"]
}
```

## 核心特性

- **默认关闭、显式隔离**：本地 `read`、`write`、`edit`、`bash` 始终操作本机；开启 `/ssh` 后额外暴露 `ssh_read`、`ssh_write`、`ssh_edit`、`ssh_bash`，并将当前远程主机与工作目录注入系统提示词。
- **跟随会话生命周期**：SSH 工作区随 `/resume`、`/fork`、`/clone`、`/new`、`/reload` 与 `/tree` 自动继承或切换；`/ssh off` 同样落盘记录，不会被恢复复活。
- **`!` / `!!` 跟随远程**：SSH 模式下，你在终端手动输入的 `!` / `!!` 会直接在远程主机当前目录执行；单条命令前加 `local:` 即可留在本地执行。
- **原生体验对齐**：四个 `ssh_*` 工具复用 Pi 原生参数 schema、截断上限、折叠展开（`Ctrl+O`）与 diff 框渲染。

## 快速使用

```text
/ssh                        # 从 ~/.ssh/config 交互选择主机
/ssh mac                    # 连接别名为 mac 的主机，自动用 pwd 解析远程目录
/ssh mac:/home/can/project  # 指定远程工作目录
/ssh user@host:/remote/path # 跳过 ~/.ssh/config 直接指定目标
/ssh status                 # 查看当前远程主机、来源与权限集成状态
/ssh off                    # 关闭 SSH 模式并记录到会话
```

主机选择器会读取本机 `~/.ssh/config` 中的 `Host ...` 别名：自动忽略 `Host *` 等通配项，直接使用别名作为 SSH 目标；未指定路径时通过 `ssh <host> pwd` 解析默认目录。即使不使用 `~/.ssh/config`，直接输入 `user@host` 同样可用。

## `!`、`!!` 与 `local:` 行为

SSH 模式开启期间，扩展会接管 Pi 的 `user_bash` 事件，让你手敲的 `!` 和 `!!` 在当前远程主机的远程目录中运行（例如 `!git status` 检查远端仓库，`!!` 依然不把输出送进模型上下文）。

只需单条命令在本地执行时，加上 `local:` 前缀：

```text
!local: pwd
!!local: uname -a
```

- `local:` 标记在执行前会被剥离；SSH 模式关闭时扩展不拦截 `!`/`!!`（此时输入 `local:` 会触发提醒）。
- 这些终端命令规则不会写入发给模型的系统提示词，模型只看到远程主机、远程目录和四个 `ssh_*` 工具。
- 远程命令会跳过 `settings.json` 中的 `shellCommandPrefix`（避免本机 `~/.bash_aliases` 污染远端），`local:` 命令仍正常应用。
- 与 `ssh_bash` 一样，远程命令运行在非交互式一次性 shell 中，不支持 `vim`/`htop` 等全屏交互程序。

## 会话持久化与恢复

连接成功后，远程主机与工作目录会写入当前会话记录：

- `/resume`、`/fork`、`/clone` 自动带回相同的远程主机与目录；
- `/new`、`/reload` 继承上一个会话的活动工作区；
- `/tree` 切到某节点时，采用该节点记录的工作区；若该节点未记录，则保持当前连接不断开；
- `/ssh off` 也会写入分支记录，因此该分支后续的 `/resume`、`/fork` 与 `/new` 不会把已关闭的连接复活；
- 恢复的工作区会在输入框上方以两行提示横幅展示（直到你发出首条消息或 `!` 命令），并在后台做一次可达性探测；若主机暂时不可达会给出告警但保留 SSH 模式，方便用 `/ssh <host>` 重连。

```text
SSH mac  /home/lin/ws/api
restored from this session file · ! and !! run remotely · prefix local: for local
```

> 恢复只继承目标主机与路径，不会接管上一个会话中仍在运行的远程命令。

## 与 `pi-permission-system` 集成

[`@gotgenes/pi-permission-system`](https://www.npmjs.com/package/@gotgenes/pi-permission-system) 默认会按本地路径规则校验扩展工具的 `input.path`，这会把远程 `/etc/nginx/nginx.conf` 或远程 `.env` 误判为本机路径。

当检测到该包已加载时（通过全局服务槽 `Symbol.for("@gotgenes/pi-permission-system:session-services")` 运行期发现，无需额外依赖或配置），本扩展会自动为 `ssh_read`、`ssh_write`、`ssh_edit` 注册路径豁免提取器，跳过本地路径门禁，仅保留按工具名配置的权限策略。`/ssh status` 会明确汇报是否对接成功。

## 复用 SSH 连接（强烈建议）

每次工具调用都会起一个独立 `ssh` 进程。在 `~/.ssh/config` 中开启 OpenSSH 连接复用，可省掉每次调用的 TCP + 密钥协商耗时：

```sshconfig
Host mac
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 120
```

- **务必保留 `ControlPersist`**：否则首个 `ssh` 进程会停在前台占住 stdout/stderr 管道，导致工具调用卡住不返回。
- `%C` 对连接信息做哈希，避免路径超过 ~108 字节的 Unix socket 长度上限。
- 120 秒空闲后 master 自动退出，无需手工清理；可用 `ssh -G <host> | rg -i '^control'` 验证是否生效。

## 调试与测试

**调试日志**：

```bash
PI_SSH_TOOLS_DEBUG=1 pi
```

每次 `ssh` 调用（含后台探测）及 `ssh_edit` 渲染异常都会追加一行到 `/tmp/pi-ssh-tools.log`（记录主机、退出码、耗时、命令与 stderr，绝不记录文件内容）。

**运行测试**（需要 Node 23+，无需真实远端主机或联网）：

```bash
npm test
```

测试通过 `test/fixtures/ssh` 模拟远端 shell，把 `ssh_*` 与 Pi 本地同名工具放在相同文件树下逐项比对行为与渲染结果。

## 运行要求与实现细节

- **环境要求**：Linux 本机（不面向 macOS/Windows）、`$PATH` 可找到 `ssh`、远端主机有 `bash`，且已配置免密密钥认证（每次调用带 `BatchMode=yes`，拒绝交互输密码或首次确认 host key；新主机请先在终端手工 `ssh` 确认一次）。
- **路径与 `~`**：相对路径按远程 cwd 解析；`~` 展开为**远端用户**的 `$HOME`（拒绝 `~user`）。
- **图片识别与二进制安全**：`ssh_write` 经 stdin 写入正文，不走 `base64 -d` 拼接；图片按文件头魔数识别（jpeg/gif/webp/非动图 png/bmp）并顺带在存在性检查时完成，不增加往返。
- **超时与断链检测**：固定附加 `ConnectTimeout=10`、`ServerAliveInterval=15`、`ServerAliveCountMax=3`；SSH 自身退出码 `255` 识别为传输故障并报出明确原因。
- **`ssh_edit` 流式预览**：会在执行前多发一次远程 `cat` 拉取修改前字节以绘制 diff 框（执行开始后、已有结果或关闭 SSH 模式时跳过）。

## 许可与演进

MIT — 见 [LICENSE](LICENSE)，`Copyright (c) 2025 Can Celik`。

<details>
<summary>展开查看上游来源与版本演进（0.1.6 → 0.2.6）</summary>

- 上游：[`ogulcancelik/pi-extensions`](https://github.com/ogulcancelik/pi-extensions) 的 `packages/pi-ssh-tools`（npm `@ogulcancelik/pi-ssh-tools` 至 `0.1.6`），通过 `git subtree split` 保留完整历史与作者归属。
- `0.2.0`：独立发布，新增 `user_bash` 路由（`!` / `!!` 跟随远程，`local:` 保留本地）。
- `0.2.1`：新增 `@gotgenes/pi-permission-system` 可选运行期集成。
- `0.2.2`：会话持久化（`/resume`/`/fork`/`/clone`/`/new`/`/reload`/`/tree`）、`BatchMode`/`ConnectTimeout`/keepalive、255 传输错误区分、远程 `~` 展开、`PI_SSH_TOOLS_DEBUG=1`、输入框上方恢复横幅。
- `0.2.3`：`ssh_edit` 原生 diff 框与流式预览、渲染异常红框兜底、`/tree` 未记录节点保活连接。
- `0.2.4`：`ssh_write` 折叠预览（10 行 + `Ctrl+O` 展开）与 `ssh_read` 标题 `:5-24` 行号范围对齐原生工具。
- `0.2.5`：引入与 Pi 原生工具逐项对拍的自动化测试套件。
- `0.2.6`：`/ssh off` 终止后续新会话继承、去重主机路径显示、提示词不再泄露终端 `!`/`local:` 细节。
- 此后由本仓库独立维护，非上游官方发布。

</details>

## 相关生态

本插件是 [**pi-share**](https://github.com/Echokovo/pi-share) 配置方案的组成部分，配套自维护扩展如下：

| 仓库 | 说明 |
|---|---|
| [pi-share](https://github.com/Echokovo/pi-share) | 轻量、低成本的 Pi 主力配置方案（扩展清单、子代理、观测记忆与 500k 窗口策略） |
| **pi-ssh-tools** | 当前仓库 — 显式 `/ssh` 远程工具集（`ssh_read` / `ssh_write` / `ssh_edit` / `ssh_bash`） |
| [pi-ask-channel-reminder](https://github.com/Echokovo/pi-ask-channel-reminder) | `ask_user_question` 超时未答时通过 `pi-channels` 推送飞书/钉钉/企微提醒 |
| [pi-update-summary](https://github.com/Echokovo/pi-update-summary) | 按需抓取待更新包的变更日志并由模型汇总 |
| [pi-hide-hf](https://github.com/Echokovo/pi-hide-hf) | 有 `HF_TOKEN` 时自动隐藏 HuggingFace 模型 |
