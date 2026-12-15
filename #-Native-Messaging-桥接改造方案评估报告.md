# Native Messaging 桥接改造方案评估报告

- **评估对象**：
  - [opentiny/web-agent-enterprise#820](https://github.com/opentiny/web-agent-enterprise/pull/820)：`feat(robot-wxt): CLI 桥接改用 Native Messaging 连接本机组件`
  - [opentiny/webmcp-sdk#609](https://github.com/opentiny/webmcp-sdk/pull/609)：`feat(webmcp-cli): WXT 桥接改用浏览器 Native Messaging 启动的本机组件`
- **评估日期**：2026-12-15

---

## 1. 总体结论

**架构方向正确、安全性显著提升，但当前实现尚不具备全量上线条件。**

- **核心收益**：用 Chrome Native Messaging 替代 `127.0.0.1:18999` WebSocket + 预共享 Token，从传输层根治了端口抢占、客户端自报角色越权、明文 Token 泄露三类安全隐患；`packages/robot-wxt/wxt.config.ts` 已提前声明 `nativeMessaging` 权限，内网 CRX 升级不会触发浏览器停用扩展。
- **核心阻断**：`webmcp-sdk#609` 明确 **Windows 暂不支持**（`runInstall` 在 `win32` 直接抛错），而 `web-agent-enterprise#820` **移除了 WebSocket 回退**。两 PR 直接合入会导致 Windows 用户彻底断联。
- **关键风险**：强依赖 `$HOME` 与浏览器配置目录的读写/改权/执行权限（AI Agent 沙箱、Snap/Flatpak、企业组策略场景易失效）；多浏览器（如 Chrome + Edge）共存时在 MCP 模式下存在明显交互断点；包装脚本写死 Node 绝对路径导致版本升级后易隐性断联。

---

## 2. 本地目录读写权限评估（无权限是否会失败？）

**结论：会直接失败。** 该方案强依赖对用户主目录（`$HOME`）及浏览器数据目录的读写、`chmod` 改权和可执行权限，任一环节受限均会导致安装失败或运行时断开。

### 2.1 各阶段依赖路径与权限矩阵

| 阶段 | 源码位置 | 涉及路径 | 所需权限 | 权限缺失时的表现 |
| --- | --- | --- | --- | --- |
| 安装期 | `install.ts` | `~/.robot-wxt/host/<ver>/`、`native-host`、`install.json`、`env.json` | 建目录、写文件、`chmod 0755/0600` | `install` 命令直接报错退出 |
| 安装期 | `install.ts` | macOS: `~/Library/Application Support/{Chrome,Chromium,Edge}/NativeMessagingHosts/`<br>Linux: `${XDG_CONFIG_HOME:-~/.config}/{google-chrome,chromium,microsoft-edge}/NativeMessagingHosts/` | 建目录、写 JSON 清单 | 清单写入失败；浏览器无法发现 host，扩展报 `not_installed` |
| 运行期 | `native-host.ts` | `~/.robot-wxt/run/`、`<pid>.sock`、`<pid>.json` | 建目录、写文件、`chmod 0700/0600`、创建 Unix Socket | `publish()` 抛错并 `shutdown(1)`，扩展重试 3 次后置 `issue: 'host_failed'` |
| 客户端期 | `host-client.ts` | `~/.robot-wxt/run/` | 读目录、`lstat` 属主/权限校验、连接 Socket | 无法发现或拒绝连接，返回 `-32063`（`BROWSER_NOT_CONNECTED`） |

### 2.2 高频踩坑场景

1. **第三方 AI Agent 沙箱环境（最高频风险）**
   Claude Code / Codex 等工具在沙箱模式（macOS Seatbelt / Linux Bubblewrap / 容器）下运行命令时，默认只开放当前项目工作区读写，**拦截对 `$HOME/.robot-wxt/run/` 的读取与 Unix Socket 连接**，也会拦截 `install` 写入浏览器 `NativeMessagingHosts/`。
   - *对比旧方案*：旧方案通过 `127.0.0.1:18999` 通信，多数沙箱允许 loopback 端口或仅需放开 localhost；新方案改用 `$HOME` 下的 Unix Socket 后，沙箱内调用 `webmcp-cli` 极易直接报 `-32063` 或 `EPERM`。
2. **Linux Snap / Flatpak 沙箱浏览器**
   Ubuntu 默认 Chromium 及部分 Linux 桌面环境的浏览器以 Snap/Flatpak 运行。沙箱内浏览器无法读取宿主 `~/.config/.../NativeMessagingHosts/`，也无权执行宿主 `~/.robot-wxt/host/native-host`，Native Messaging 基本不可用。
3. **企业终端策略 / MDM 限制**
   若企业浏览器组策略设置了 `NativeMessagingBlocklist: ["*"]` 或 `NativeMessagingUserLevelHosts: false`，浏览器会直接拒绝启动用户级 host（扩展侧报 `forbidden`，用户侧无解）。
4. **受限文件系统（云桌面 / VDI / NFS `$HOME`）**
   - `$HOME` 挂载为 `noexec`：浏览器 `execve` 执行 `~/.robot-wxt/host/native-host` 失败。
   - `$HOME` 为 NFS/SMB 网络盘：Unix Domain Socket 创建失败（`EOPNOTSUPP`）或 `chmod 0700` 不生效，导致 `publish()` 崩溃或 `host-client.ts` 权限检查拒连。
5. **目录属主污染**
   若用户曾用 `sudo` 触发过目录创建导致 `~/.robot-wxt/run` 属主不是当前 `uid`，`host-client.ts` 的 `isOwnedByCurrentUser` 校验会直接拒绝连接（有意防提权设计，但需依赖提示让用户手工删目录）。

> 注：macOS TCC 权限主要限制 `Desktop`、`Documents`、`Downloads` 等目录，不拦截 `~/Library/Application Support/` 与 `~/.robot-wxt/`，常规本地开发机上不会因 TCC 失败。

---

## 3. 多浏览器共存评估（Chrome 与 Edge 同时安装插件）

用户同时在 Chrome 和 Edge（或同一浏览器的多个 Profile）安装并启用了插件时，第三方 Agent 的连接行为如下：

### 3.1 当前方案的实际行为

1. **安装阶段**：`install.ts` 的 `installManifestFiles()` 会把清单写入**所有数据目录已存在的浏览器**（Chrome、Chromium、Edge）。
   - 若 Chrome 与 Edge 上的扩展 ID **相同**（如同一份正式版 CRX），两者都在 `allowed_origins` 中，都会各自拉起一个 `native-host` 进程，并在 `~/.robot-wxt/run/` 下各自写入 `<pid>.sock` 与 `<pid>.json`（含 `browser.brands`、`instanceId`、`extensionVersion`、`pid`）。
   - 若扩展 ID **不同**且用户只在 Chrome 复制执行过一次 `install`，Edge 侧会因不在 `allowed_origins` 中报 `forbidden`（不会与 Chrome 冲突）；若用户在两边都执行过 `install`，`mergeManifest` 会合并两个 ID，两者同时在线。
2. **发现与选择阶段（`host-client.ts` `selectHost()`）**：
   - **仅 1 个浏览器启用并在线**：自动连接该唯一实例。
   - **Chrome 与 Edge 同时在线，且未指定目标**：**不会静默猜测，也不会像旧方案那样被后连者覆盖**，而是直接报错 **`-32064`（`BROWSER_AMBIGUOUS`）**，输出所有在线候选的品牌与 `instanceId`，要求通过 `--browser <品牌或 instanceId>` 或环境变量 `WEBMCP_BROWSER` 指定。
   - **指定目标后**：按 `instanceId` 精确/前缀（≥ 4 位）匹配，或按 `browserBrand`（如 `chrome`、`edge`）不区分大小写子串匹配。若同一品牌存在多个 Profile（如两个 Chrome Profile），`--browser chrome` 仍会报 `-32064`，必须改用 `instanceId`。
3. **MCP 会话固定机制（`wxt-adapter.ts`）**：
   - MCP Server 启动时不连浏览器；**首次工具调用**时发现并锁定 `pinnedInstanceId`。
   - 会话期间若该浏览器关闭，后续调用返回 **`-32065`（`BROWSER_NOT_FOUND`）**，**不会静默切换到另一个浏览器**，避免把操作误发到另一账号的浏览器中。

### 3.2 多浏览器场景的评估结论与痛点

| 维度 | 评估 | 说明 |
| --- | --- | --- |
| **安全性与确定性** | **优于旧方案** | 彻底消除了旧方案「谁最后连入就抢占 18999 端口、指令串号」的严重隐患。 |
| **CLI 单次调用体验** | 良好 | 报错 `-32064` 后用户或 Agent 可直接在命令行追加 `--browser chrome` 或 `--browser edge` 重试。 |
| **MCP 模式体验（主要痛点）** | **较差** | MCP Server 由外部 Agent（Claude Code / Cursor）按静态配置拉起，**未提供运行时切换/选择浏览器的 MCP 工具**，也无法在单次工具调用参数里传 `browser`。一旦用户同时开着 Chrome 和 Edge 且都开了插件，MCP 工具调用直接卡死在 `-32064`，用户必须改 MCP 配置加 `--browser` / `WEBMCP_BROWSER` 并重启 MCP Server，或手动停用其中一个浏览器的插件。 |
| **多 Profile 识别成本** | 偏高 | 同一浏览器开两个 Profile 时必须用 `instanceId` 区分，但 Spec 未支持用户为实例命名，扩展面板也没有突出展示短 `instanceId` 供复制，用户通常需要跑 `webmcp-cli --mode wxt doctor` 排查。 |

---

## 4. 可行性评估（跨平台、部署与生态）

| 评估维度 | 状态 | 详细说明 |
| --- | --- | --- |
| **Windows 支持** | **阻断项** | `install.ts` 第 217 行对 `win32` 直接抛错（注册表 `HKCU` 清单、`.bat` 包装脚本、命名管道逻辑均未实现），且 PR #820 无 WebSocket 回退。 |
| **浏览器清单覆盖** | 偏窄 | 仅自动探测 `Google Chrome`、`Chromium`、`Microsoft Edge`；未覆盖 Chrome Beta/Dev/Canary、Arc、Brave、Vivaldi 等常见 Chromium 系浏览器（需手动传 `--user-data-dir`）。 |
| **安装耗时与内网兼容** | 有摩擦 | 面板命令为 `npx -y @opentiny/webmcp-cli@0.2.0 --mode wxt install ...`，而 `install.ts` 内部再次调用 `npm install --prefix ~/.robot-wxt/host/<ver>`，相当于**下载安装两次**。在弱网或内网私有 registry 环境下耗时长且易受代理/源配置影响。 |
| **版本耦合** | 偏紧 | 扩展侧硬编码 `WEBMCP_CLI_VERSION = '0.2.0'`，且协议主版本升至 `2.0.0` 并拒绝不兼容版本，双仓库发版必须严格对齐。 |

---

## 5. 稳定性评估

1. **包装脚本写死 Node 绝对路径（高概率断联）**
   `install.ts` 将安装时的 `process.execPath` 硬编码进 `~/.robot-wxt/host/native-host`。开发者使用 `nvm` / `fnm` / `volta` 切换/卸载旧版本，或 `brew upgrade node` 升级后，原路径失效，浏览器拉起 host 直接失败（`host_failed`），用户必须重新执行 `install`。
2. **Host → 扩展 1 MiB 单帧硬上限（中风险）**
   Chrome Native Messaging 强制限制 host 发往扩展的单帧 ≤ 1 MiB，超限会被浏览器直接断开端口并杀掉 host（所有在线客户端一起中断）。
   - 当前对页面侧请求（`-32060`）与 `system/bash` 输出（截断 + 拆帧）已做防护。
   - **隐患**：客户端通过 `tool/call` 向扩展发送超过 ~1 MB 的参数会直接 `-32060` 失败（原 WebSocket 无此硬上限）；未来接入 `fs/*` 读写大文件前必须补齐分片机制。
3. **Unix Domain Socket 路径长度限制（边界风险）**
   macOS `sun_path` 上限 104 字节（Linux 108 字节）。默认 `~/.robot-wxt/run/<pid>.sock` 通常安全，但用户名过长或通过 `ROBOT_WXT_HOME` 指向深层目录（如 CI / 临时测试目录）时，`server.listen` 会报 `EINVAL`。
4. **stdio 通道污染风险**
   Native Messaging 复用 stdout 传二进制帧。虽已重定向 `console`，但若原生扩展（如 `node-pty`）或底层依赖直接向 fd 1 输出任何日志/警告字节，会立刻破坏 4 字节长度头并引发端口断开（`protocol_error`）。
5. **常驻进程与 Service Worker 生命周期（设计扎实）**
   - 启用期间端口常开，每个启用插件的 Profile 常驻 1 个 Node 进程（约 40–70 MB RSS），因插件默认停用，对普通用户无开销。
   - 未安装/断开时用 `chrome.alarms` 解决 MV3 Service Worker 30 秒回收丢失 `setTimeout` 的问题；错误码分类清晰，避免死循环重连；host 监听 stdin EOF/close 自动清理子进程、socket 与元数据，启动时清理 `removeStaleHosts`。

---

## 6. 改进建议（按优先级）

1. **【P0 · 合入前必做】补齐 Windows 支持，或暂缓移除 WebSocket 回退**
   在 `webmcp-cli` 完成 Windows `HKCU` 注册表清单、`.bat` 包装脚本及命名管道验证之前，不应合入移除 WebSocket 回退的 PR #820。
2. **【P1 · 解决多浏览器 MCP 断点】补充运行时选择能力与清晰标识**
   - MCP 模式增加只读工具（如 `browser_list_instances`）或允许工具参数可选传入 `browser` / 提供 `browser_select` 绑定当前会话目标，避免多浏览器同时在线时直接卡死在 `-32064`。
   - 在扩展桥接面板中直接展示当前实例的短 `instanceId`（并支持一键复制或附带 `--browser <id>` 的命令），降低多 Profile 定位成本。
3. **【P1 · 解决目录权限与路径长度风险】支持运行目录回退**
   - `runDir` 支持优先或回退至系统临时运行目录（如 `XDG_RUNTIME_DIR` 或 `/tmp/robot-wxt-<uid>/`，权限 `0700`），规避 `$HOME` 为 NFS、沙箱只读或 `sun_path` 超 104 字节的问题。
   - 在帮助文档与 `doctor` 输出中明确列出 AI Agent 沙箱（Claude Code / Codex）需要放行的目录路径。
4. **【P1 · 提升长期稳定性】包装脚本增加 Node 路径回退**
   `~/.robot-wxt/host/native-host` 优先执行记录的 `node` 绝对路径，当该文件不存在时回退查找 `env.json` 中保存的 `PATH` 及常见路径（`/opt/homebrew/bin/node`、`/usr/local/bin/node`），降低 `nvm`/`brew` 升级导致的断联率。
5. **【P2 · 优化安装体验】扩充浏览器探测并减少重复下载**
   - `browserDataDirs()` 补齐 Chrome Beta/Dev/Canary、Brave、Arc 等常见 Chromium 浏览器。
   - `install` 若检测到当前非 `_npx` 临时目录安装，优先复用已有包或给出明确的 npm registry 失败诊断提示。
