# T3 Code

- 简介：驱动多个编码 agent（Claude Code、Codex 等）的 GUI 和编排层，自带订阅。thread、worktree、checkpoint 都由 T3 的服务器管理，网页、桌面、手机都只是客户端。
- 官网：https://t3.codes/
- 仓库：https://github.com/pingdotgg/t3code
- 安装：桌面版 `T3 Code (Beta).app`，自带 CLI `t3`（`~/.local/bin/t3`）
- 数据目录：`~/.t3`；设置文件 `~/.t3/userdata/settings.json`（保存后 T3 立即重新读取）

本机的配置：T3 服务器跑在 Mac 上，接两个 provider：

| Provider | 跑在哪 | 账号和出口 |
| --- | --- | --- |
| Codex | Mac 本机 | 第三方订阅，`~/.codex/config.toml` 里的自定义 provider |
| Claude Code | cc-runtime（`/Users/zeke/workspace/github_work/cc-runtime`）的开发机容器里 | 开发机自己的 claude.ai 登录，走开发机的网关出口；Bash 经 remote-shell 回到 Mac 执行 |

## 备份文件

| 文件 | 本机位置 | 说明 |
| --- | --- | --- |
| [t3-claude](config/t3-claude) | `~/.local/bin/t3-claude` | 包装脚本：T3 把它当作 claude 来调用，脚本再用 `docker exec` 在开发机里启动真正的 claude |
| [io.t3-claude.mcp-tunnel.dev-california.plist](config/io.t3-claude.mcp-tunnel.dev-california.plist) | `~/Library/LaunchAgents/` | dev-california 的 MCP 反向隧道 |
| [io.t3-claude.mcp-tunnel.dev-california-louis.plist](config/io.t3-claude.mcp-tunnel.dev-california-louis.plist) | `~/Library/LaunchAgents/` | dev-california-louis 的 MCP 反向隧道 |
| [settings.snippet.json](config/settings.snippet.json) | 合并进 `~/.t3/userdata/settings.json` | 两个 Claude 实例和 worktree 位置 |

## 整体结构

```
T3 桌面版（Mac，127.0.0.1:3773）
 ├─ Codex 实例 ──► 本机 codex ──► 第三方订阅
 └─ Claude 实例（binaryPath = ~/.local/bin/t3-claude-<开发机>）
      └─ docker exec -i -u dev -w <cwd> cc-runtime-<开发机>-1 claude …
           ├─ claude 的 API 请求 ──► 开发机网关 ──► Anthropic
           ├─ Bash ──► remote-shell ──► Mac 的 zsh（GUI 登录会话）
           └─ T3 的 MCP（容器内 127.0.0.1:3773）
                └─ SSH 反向隧道（LaunchAgent）──► Mac 的 127.0.0.1:3773
```

T3 的 Claude adapter 把 `binaryPath` 交给 Claude Agent SDK，SDK 带着 `cwd` 和完整的环境变量直接 spawn 它，通过 stdin/stdout 的 stream-json 通信。所以只要换一个可执行文件，就能把 claude 放到别的地方运行。

## 配置步骤

前提：cc-runtime 已部署，开发机在运行、已登录 claude.ai，`cc-runtime check remote-shell` 通过；`~/.ssh/config` 里有能免密登录开发机的别名（本机是 `dev-CA` → 2223、`dev-CA-louis` → 2224）。

### 1. 包装脚本

```sh
cp config/t3-claude ~/.local/bin/t3-claude && chmod +x ~/.local/bin/t3-claude
cd ~/.local/bin
ln -sf t3-claude t3-claude-dev-california
ln -sf t3-claude t3-claude-dev-california-louis
```

脚本按调用名 `t3-claude-<开发机>` 找到容器 `cc-runtime-<开发机>-1`。它做的几件事：

- **工作目录**：只有 `/Users/zeke/workspace`、`/Users/zeke/Downloads` 下的目录在开发机里路径相同，原样传进去；其他目录（例如 T3 探测时的服务器 cwd）退到 `/home/dev`。不能悄悄换成别的 Mac 目录，否则容器里的 Read/Edit 和 Mac 上的 Bash 看到的相对路径会对不上。
- **环境变量**：Mac 的 PATH、HOME 不能带进容器，只转发 `CLAUDE_*`、`T3CODE_*`、`MCP_*` 等。不转发 `CLAUDE_CONFIG_DIR`，容器里的 claude 用它自己的 `~/.claude`。
- **thread ID**：把 `T3CODE_THREAD_ID` 再以 `CC_REMOTE_ENV_T3CODE_THREAD_ID` 传一份，remote-shell 会去掉前缀带到 Mac 上的命令里，T3 靠它把 agent 开的端口归到对应 thread。
- **停止时清理**：每次启动带一个随机的 `T3_CLAUDE_RUN_ID`，停止时按这个标记清掉容器里的进程，见下面的「坑」。

单独验证：

```sh
cd /Users/zeke/workspace/<任意项目>
t3-claude-dev-california --version
t3-claude-dev-california auth status
t3-claude-dev-california -p --model haiku --allowedTools Bash -- \
  'Run this Bash command and reply with only its raw output: echo "$(uname -s) $(launchctl managername) cwd=$(pwd)"'
# 应输出 Darwin Aqua cwd=<当前目录>
```

### 2. 影子配置目录

T3 会在 Mac 上读 Claude 配置目录：恢复会话时读 `projects/` 里的历史，`$` 菜单列 `skills/`。这些文件在开发机的家目录里（Mac 上的 `cc-runtime/dev-runtimes/<开发机>/home/.claude`），但不能把 T3 直接指向那里，原因见「凭据和出口」。在 Mac 上建一个只含软链接的影子目录：

```sh
for m in dev-california dev-california-louis; do
  src=/Users/zeke/workspace/github_work/cc-runtime/dev-runtimes/$m/home/.claude
  dst=~/.config/t3-claude/$m
  mkdir -p "$dst"
  for x in projects skills plugins settings.json; do
    [ -e "$src/$x" ] && ln -sfn "$src/$x" "$dst/$x"
  done
done
```

只链这四项，**不要链 `.credentials.json` 和 `.claude.json`**。

### 3. T3 设置

把 [settings.snippet.json](config/settings.snippet.json) 合并进 `~/.t3/userdata/settings.json`（先备份）。也可以在 Settings → Providers 里手动加 Claude 实例：

| 字段 | 值 |
| --- | --- |
| Binary path | `~/.local/bin/t3-claude-<开发机>` |
| CLAUDE_CONFIG_DIR path | `~/.config/t3-claude/<开发机>` |
| Launch arguments | `--no-chrome`：T3 在 Mac 上发现 Claude in Chrome 扩展会自动开启它，容器里用不了 |

同时把 **Settings → Worktrees → Worktree location** 改成 `/Users/zeke/workspace/.t3-worktrees`。默认位置 `~/.t3/worktrees` 开发机看不到，worktree thread 里的 claude 会找不到目录。

### 4. MCP 反向隧道

T3 给 claude 的 MCP 地址是 `http://127.0.0.1:3773/mcp`。claude 在容器里，这个地址指向容器自己。用 SSH 反向转发，把容器的 `127.0.0.1:3773` 接回 Mac：

```sh
cp config/io.t3-claude.mcp-tunnel.*.plist ~/Library/LaunchAgents/
for m in dev-california dev-california-louis; do
  launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/io.t3-claude.mcp-tunnel.$m.plist
done
launchctl print gui/$(id -u)/io.t3-claude.mcp-tunnel.dev-california-louis | grep -E 'state|pid'
```

- 这条连接由 Mac 主动连进开发机，不经过网关，cc-runtime 的配置不用改。比在网关里加 tunnel 简单。
- `ExitOnForwardFailure=yes` 加上 `KeepAlive`：端口被占或断线时，每 20 秒重试一次。日志在 `~/Library/Logs/t3-claude-mcp-tunnel-<开发机>.log`。
- 验证：`docker exec -u dev cc-runtime-<开发机>-1 curl -s http://127.0.0.1:3773/.well-known/t3/environment`，返回的 `environmentId` 应该和 Mac 上 `~/.t3/userdata/environment-id` 一致。

### 5. Codex

不用额外配置。T3 驱动的就是本机的 `codex`，读的也是同一个 `~/.codex/config.toml`。自定义 provider 配了 `requires_openai_auth = false`，token 写在配置里，所以 `codex login status` 显示 `Not logged in` 也能用，**不要执行 `codex login`**。用 CC Switch 切换配置后，新开的 session 才会用新配置。

### 6. 端到端验证

```sh
d=/Users/zeke/workspace/t3-smoke
mkdir -p $d && cd $d && git init -q && echo smoke > README.md && git add . && git commit -qm init
t3 project add $d
t3 thread start . --provider claude-louis --model claude-haiku-5-5 --wait \
  'Run: echo "$(uname -s) $(launchctl managername) cwd=$(pwd)". Then call t3_worktree_status and report the project root.'
t3 thread start . --worktree main --provider claude-louis --model claude-haiku-5-5 --wait \
  'Run: echo "$(pwd) branch=$(git branch --show-current)"'   # 应在 /Users/zeke/workspace/.t3-worktrees/ 下
t3 thread start . --provider codex --model <codex 模型> --wait 'Run: echo "$(uname -s) cwd=$(pwd)"'
# 清理
t3 project remove --force <项目 id>
git -C $d worktree list   # 先 git worktree remove 掉测试 worktree
rm -rf $d
```

## 凭据和出口

原则：**开发机的 Claude 账号只能从开发机的网关出口访问 Anthropic，不能从 Mac 的出口访问。**

- **额度显示不受影响**：T3 显示的 5 小时和 7 天额度，是通过 SDK 给 claude 进程发 `get_usage` 控制请求拿到的，请求由 claude 自己发出，走开发机的出口。手动验证：

  ```sh
  { printf '%s\n' '{"type":"control_request","request_id":"i","request":{"subtype":"initialize"}}'; sleep 6
    printf '%s\n' '{"type":"control_request","request_id":"u","request":{"subtype":"get_usage","skip_behaviors":true}}'; sleep 12
  } | t3-claude-dev-california-louis --input-format stream-json --output-format stream-json --verbose | grep '"u"'
  ```

- **T3 自己直接访问 Anthropic 的地方**：「重置额度」（reset credits）会读配置目录里的 `.credentials.json`，由 T3 服务器请求 `api.anthropic.com/api/oauth/usage`。目前的版本（0.1.16）在 macOS 上读 token 的函数直接返回空，这个请求不会发出；授权 usage access 后，T3 还会读 `.claude.json` 里的组织 ID。影子目录里两个文件都没有，以后 T3 改了实现也不会从 Mac 出口带着开发机的凭据访问 Anthropic。
- **usage access 弹窗**：只控制上面两件事，在这套配置下选允许或拒绝都安全。
- **代价**：T3 界面里没有「重置额度」按钮。

## 坑

- **`docker exec` 的客户端被杀，容器里的进程不会跟着退出**（Docker 的已知行为）。T3 停止 claude 时可能对整个进程组发 SIGKILL，包装脚本的 trap 来不及运行，容器里的 claude 会继续跑，还会重试刚才的命令。所以脚本另外起了一个看门狗：
  - 用 `perl -e 'setpgrp(0,0); exec …'` 放进单独的进程组，不跟着一起被杀。
  - 去掉 T3 的进程标记 `T3CODE_CLAUDE_CLI`，否则 T3 会把它当作 claude 的子进程一起清理。
  - 不持有 stdout/stderr，否则 T3 会一直等这两条管道关闭。
  - 包装脚本退出后，按 `T3_CLAUDE_RUN_ID` 清理容器里剩下的进程。

  Mac 上 claude 跑的命令由 remote-shell 在连接断开时清理。正常结束、SIGTERM、整组 SIGKILL 三种情况都验证过。
- **macOS 的 `/bin/bash` 是 3.2**：脚本里空数组要写成 `${arr[@]+"${arr[@]}"}`，否则 `set -u` 会报 unbound variable。
- **测试 claude 时参数顺序**：`--allowedTools` 的值可以有多个，后面紧跟的 prompt 会被当成工具名。prompt 前面加 `--`。
- **3773 端口冲突**：如果在桌面版里用 Desktop-managed SSH 把开发机加成过 environment，T3 会在容器里起一个自己的服务器（`/home/dev/.t3`，监听容器内 `127.0.0.1:3773`）。这时 MCP 会连到那个服务器并返回 401，隧道也起不来。需要在 Settings → Environments 里删掉那个 environment。
- **端口写死 3773**：桌面版的 T3 换了端口（看 `~/.t3/userdata/server-runtime.json`）时，要同步修改两个 plist。
- **项目必须放在共享目录下**：项目不在 `/Users/zeke/workspace` 或 `/Users/zeke/Downloads` 下时，remote-shell 会拒绝执行 Bash。
- **附件**：图片以外的附件存在 `~/.t3/userdata/attachments`，开发机看不到这个目录，可能读不到。这一点还没验证。
- **T3 自带的「Claude」实例**用的是 Mac 本机的 claude，走 Mac 的出口。不需要的话在 Settings → Providers 里关掉。

## 撤销

```sh
for m in dev-california dev-california-louis; do
  launchctl bootout gui/$(id -u)/io.t3-claude.mcp-tunnel.$m
  rm ~/Library/LaunchAgents/io.t3-claude.mcp-tunnel.$m.plist
done
rm ~/.local/bin/t3-claude ~/.local/bin/t3-claude-dev-california ~/.local/bin/t3-claude-dev-california-louis
rm -r ~/.config/t3-claude
```

再从 `settings.json` 里删掉 `claude-california`、`claude-louis` 两个实例，并清空 `worktreesDirectory`。
