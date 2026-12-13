# pi-ssh-tools

[简体中文](README.md) | **English**

Explicit SSH tools for [Pi](https://github.com/earendil-works/pi). Turn SSH mode on only when you need it, keep local `read`/`write`/`edit`/`bash` untouched, and give the agent a dedicated remote toolset (`ssh_read`, `ssh_write`, `ssh_edit`, `ssh_bash`) while routing your own `!` and `!!` commands to the active host.

> 🔗 Part of [**pi-share**](https://github.com/Echokovo/pi-share/blob/main/README.en.md) — a lightweight, low-cost Pi configuration setup.

> Standalone, independently maintained fork of `pi-ssh-tools`, originally written by [Can Celik](https://github.com/ogulcancelik) inside the [`pi-extensions`](https://github.com/ogulcancelik/pi-extensions) monorepo. MIT licensed with the original copyright intact — see [License & provenance](#license--provenance).

## Preview

**Interactive `/ssh` host picker (from `~/.ssh/config`) and active session footer**:

![Interactive /ssh host picker and active session status](docs/assets/ssh-picker.png)

**Native Pi tool frames**: `ssh_read` renders line ranges in the title, `ssh_edit` draws Pi's own diff frame with streaming preview, and `ssh_bash` mirrors native collapse/timing behavior:

![Native Pi frames for ssh_read, ssh_edit, and ssh_bash](docs/assets/ssh-tools-preview.png)

## Install

```bash
pi install git:github.com/Echokovo/pi-ssh-tools
```

Or add manually to `~/.pi/agent/settings.json`:

```json
{
  "packages": ["git:github.com/Echokovo/pi-ssh-tools"]
}
```

## What it does

- Default is off; local `read`, `write`, `edit`, and `bash` always stay local.
- When SSH mode is active, the agent gets `ssh_read`, `ssh_write`, `ssh_edit`, and `ssh_bash`, and the active host and remote cwd are injected into the system prompt.
- SSH mode follows the session across `/resume`, `/fork`, `/clone`, `/new`, `/reload`, and `/tree`; `/ssh off` is recorded too.
- While SSH mode is active, `!` and `!!` commands you type run on the remote host; prefix a command with `local:` to keep that single command local.

## Usage

```text
/ssh                        # pick a host from ~/.ssh/config
/ssh mac                    # connect to host alias mac (resolves cwd via pwd)
/ssh mac:/home/can/project  # connect with an explicit remote directory
/ssh user@host:/remote/path # bypass ~/.ssh/config and connect directly
/ssh status                 # show active host, workspace origin, and permission-system status
/ssh off                    # turn SSH mode off and record it in the session
```

The picker reads `Host ...` aliases from `~/.ssh/config`, ignoring wildcards like `Host *`. If no path is given, the remote working directory is resolved with `ssh <host> pwd`. `~/.ssh/config` is purely a convenience layer and is not required.

## How `!`, `!!`, and `local:` behave

While SSH mode is on, this package handles Pi's `user_bash` event and runs `!` and `!!` commands in the active remote working directory (`!!` still keeps output out of the model context). To run one command locally:

```text
!local: pwd
!!local: uname -a
```

- `local:` is stripped before execution. With SSH mode off, `!` and `!!` are not intercepted, and using `local:` prints a warning.
- None of `!`, `!!`, or `local:` is mentioned in the system prompt sent to the model.
- `shellCommandPrefix` from settings is skipped for remote commands (since it typically sources local shell files like `~/.bash_aliases`), while still applying to `local:` commands.
- Remote commands run in a non-interactive one-shot shell like `ssh_bash`; full-screen interactive programs (`vim`, `htop`) are not supported.

## SSH mode follows the session

Connecting records the host and remote cwd into the session:

- `/resume`, `/fork`, and `/clone` restore the same host and remote cwd.
- `/new` and `/reload` inherit the workspace from the session you were just in.
- `/tree` switches to the workspace recorded on the target node, and keeps the active workspace if that node recorded none.
- `/ssh off` is recorded on the branch and ends inheritance for subsequent `/new` sessions, so closed workspaces do not silently resurrect.
- A restored workspace is announced in a two-line banner above the editor until your first message or `!` command, accompanied by a background reachability probe:

```text
SSH mac  /home/lin/ws/api
restored from this session file · ! and !! run remotely · prefix local: for local
```

> Recovery opens a fresh SSH connection; commands that were mid-flight when a session ended are not resumed.

## Integration with `pi-permission-system`

[`@gotgenes/pi-permission-system`](https://www.npmjs.com/package/@gotgenes/pi-permission-system) resolves `input.path` against the local filesystem by default, which misclassifies remote paths like `/etc/nginx/nginx.conf` or remote `.env`.

When that package is loaded, `pi-ssh-tools` discovers it at runtime via `Symbol.for("@gotgenes/pi-permission-system:session-services")` (no extra dependency or config needed) and exempts `ssh_read`, `ssh_write`, and `ssh_edit` from local path gates while preserving per-tool permission rules. `/ssh status` reports whether the integration is active.

## Reusing the SSH connection

Each tool call spawns its own `ssh` process. Enabling OpenSSH multiplexing in `~/.ssh/config` eliminates repeated TCP + key-exchange handshakes:

```sshconfig
Host mac
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 120
```

- **Keep `ControlPersist`**: without it, the first `ssh` process stays in the foreground holding stdout/stderr pipes open and calls can hang.
- `%C` hashes connection parameters so the socket path stays under the ~108-byte Unix socket limit.
- The master exits automatically after 120 idle seconds; verify with `ssh -G <host> | rg -i '^control'`.

## Debugging & tests

**Debug log**:

```bash
PI_SSH_TOOLS_DEBUG=1 pi
```

Appends one line per `ssh` call (and any `ssh_edit` renderer failure) to `/tmp/pi-ssh-tools.log` with host, exit code, duration, command, and stderr. File contents are never logged.

**Test suite** (requires Node 23+, runs locally with zero network calls):

```bash
npm test
```

Uses `test/fixtures/ssh` as a stand-in `ssh` to compare `ssh_read`, `ssh_write`, `ssh_edit`, and `ssh_bash` directly against Pi's built-in local tools across isolated temp trees and `ToolExecutionComponent` renders.

## Requirements & implementation notes

- **Requirements**: Linux local machine (macOS and Windows are not targeted), local `ssh` in `$PATH`, remote `bash`, and non-interactive key-based auth (`BatchMode=yes` is always set; add your key to `ssh-agent` or `IdentityFile` and accept new host keys once manually).
- **Paths & `~`**: relative paths resolve against the remote cwd; `~` expands against the **remote** user's `$HOME` (`~user` is rejected).
- **Binary & images**: `ssh_write` streams content over stdin rather than `base64 -d` shell snippets; image reads sniff leading magic bytes (jpeg, gif, webp, non-animated png, bmp) alongside the existence check with no extra round trip.
- **Timeouts & transport errors**: every `ssh` call sets `ConnectTimeout=10`, `ServerAliveInterval=15`, and `ServerAliveCountMax=3`. Recognized exit code `255` failures are reported as SSH transport errors.
- **`ssh_edit` streaming preview**: performs one extra remote `cat` before execution to render the pre-edit diff frame (skipped once execution starts, after a result arrives, or when SSH mode is off).

## License & provenance

MIT — see [LICENSE](LICENSE), `Copyright (c) 2025 Can Celik`.

<details>
<summary>Show upstream provenance and release notes (0.1.6 → 0.2.6)</summary>

- Upstream: [`ogulcancelik/pi-extensions`](https://github.com/ogulcancelik/pi-extensions), package `packages/pi-ssh-tools` (`@ogulcancelik/pi-ssh-tools` up to `0.1.6`), split with `git subtree split` preserving upstream commit history and authorship.
- `0.2.0`: standalone release adding `user_bash` routing (`!` / `!!` follow remote host, `local:` keeps single command local).
- `0.2.1`: optional runtime integration with `@gotgenes/pi-permission-system`.
- `0.2.2`: session persistence (`/resume`, `/fork`, `/clone`, `/new`, `/reload`, `/tree`), `BatchMode`/`ConnectTimeout`/keepalive, exit-255 transport diagnostics, remote `~` expansion, `PI_SSH_TOOLS_DEBUG=1`, and above-editor restore notice.
- `0.2.3`: native `ssh_edit` diff box and streaming preview, red error-frame fallback on renderer exceptions, `/tree` preservation on unrecorded nodes.
- `0.2.4`: native 10-line collapsed preview for `ssh_write` (`Ctrl+O`) and `:5-24` line-range titles for `ssh_read`.
- `0.2.5`: parity test suite comparing `ssh_*` tools against Pi's native local tools.
- `0.2.6`: `/ssh off` stops inheritance across subsequent `/new` sessions, deduplicated host/path display, and cleaner per-turn system prompt.
- Maintained independently from here on; not an upstream release and not endorsed by the original author.

</details>

## Ecosystem

Part of the [**pi-share**](https://github.com/Echokovo/pi-share/blob/main/README.en.md) setup:

| Repository | Description |
|---|---|
| [pi-share](https://github.com/Echokovo/pi-share/blob/main/README.en.md) | Lightweight, low-cost Pi configuration (extensions, subagents, observational memory, 500k context cap) |
| **pi-ssh-tools** | This repo — explicit `/ssh` remote toolset (`ssh_read`, `ssh_write`, `ssh_edit`, `ssh_bash`) |
| [pi-ask-channel-reminder](https://github.com/Echokovo/pi-ask-channel-reminder/blob/master/README.en.md) | Push IM reminders via `pi-channels` when `ask_user_question` waits too long |
| [pi-update-summary](https://github.com/Echokovo/pi-update-summary/blob/main/README.en.md) | Fetch and summarize changelogs for pending Pi package updates on demand |
| [pi-hide-hf](https://github.com/Echokovo/pi-hide-hf/blob/main/README.en.md) | Hide HuggingFace models when `HF_TOKEN` is present |
