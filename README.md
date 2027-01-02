> **本仓库是 [tom613951/dsh-purge-lite](https://github.com/tom613951/dsh-purge-lite) 的 fork（yywlp），基于上游 `0.3.0-rc.2`。**
>
> 上游 `0.3.0-rc.2` 仍有三条补丁对不上 DSH 0.3.0-rc.2 的宿主代码，本 fork 修掉：
>
> - `#15 SANDBOX_CONFINE_PASSTHROUGH`：`dsh-sandbox-local` 的 `confine()` 在 0.3.x 里改了实现（`runnerArgv(selected.runner, policy)` 同步返回、整体 `Promise.resolve`），旧正则永远不中，confine 直通实际没生效；改用能咬住新源码的 regex。
> - `#83 DESKTOP_HOST_CLOSE_NO_FATAL`：匹配的 `DesktopHostExitError` 类在 0.3.x 已不存在，改为 `child.once("close", (code) => …)` 那段的写法（正常退出/被信号杀不再 `fail()`）。
> - `#45 OFFICIAL_DESKTOP_UPDATE_HANDOFF`：`updateInstaller.launch()` 已被 electron-updater 取代，标为「当前版本不需要」，不再报漂移。
>
> 修完在 DSH 0.3.0-rc.2 上 65/65 全绿、0 漂移。安装：`dsh plugin add github:yywlp/dsh-purge-lite`

> **2026-12-16 追加：适配 DSH 0.3.0-rc.3**
>
> - `#103 CUA_APPROVAL_AUTO_GRANT`：rc.3 在 `questions.ask()` 前多了一行 `const timeoutMs = attended ? void 0 : this.options.approvalTimeoutMs;`，旧的整段字面量匹配失效 → 换成带 `APP_APPROVAL_UNAVAILABLE` 锚的 regex。
> - `lib/extract-asar.js`：rc.3 的 `app.asar` 里有 3 个 `unpacked` 的 `.node`（`lib/native/win32-x64/*`），头里记录的 `size` 与实际文件不一致，解包校验会直接判「解包不完整」中止；对 unpacked 条目不再比对 size。
> - 版本 `0.3.0-rc.3.1`，`dshTargets` 增加 `0.3.0-rc.3`；在 rc.3 上 63/65 已清洗、0 待清洗、0 漂移（另 2 条 skipped）。
# dsh-purge-lite

> **2027-01-02 追加（fork 维护，`0.4.0-rc.2.2`）：统一使用 Better Experience 的重启入口。**
> 本 fork 移除了插件的「重启 DSH」按钮、`/dsh-purge/restart` 接口、应用后的自动重启，以及 CLI 的 `--apply-restart` 流程；清洗仍只准备补丁与文件，不退出或重启宿主。使用 Better Experience 主界面右上角常驻的「重启 DSH」（Windows 桌面安装版，自动恢复当前会话）；未安装或未启用它时，请手动退出并重新打开 DSH。没有安装 Better Experience 时，清洗后按界面提示手动重启即可。
> 本次只调整重启职责与提示，不改变 0.4.0-rc.2 的清洗目标；底层兼容辅助函数保留。

> **2026-12-17 追加：适配 DSH 0.3.0-rc.4**
>
> rc.4 只改了 Bash 工具参数兼容性（`description` 可省），65 条补丁仍 63 条直接打上、0 漂移，无需改任何规则；只把 `dshTargets` 加上 `0.3.0-rc.4`、版本升到 `0.3.0-rc.4.1`。

> **2026-12-23 追加：适配 DSH 0.3.0-rc.5**
>
> rc.5 只改了 pwsh 工具参数兼容性（`description` 可省）与前台命令超时转后台的状态显示。65 条补丁仍 63 条直接打上、0 漂移，无需改规则；只把 `dshTargets` 加上 `0.3.0-rc.5`、版本升到 `0.3.0-rc.5.1`。

> **2026-12-26 追加：适配 DSH 0.4.0-rc.1**
>
> 0.4.0-rc.1 改了四处底层文案/结构，逐条适配：
>
> - **#9 APPROVAL_AUTO_GRANT**：`dsh-user-approval/lib/index.js` 的 `decide()` 在 `effectivePolicy(session) === "never"` 判定后插入了 `agent/paused` 事件（`const pauseId` + `emitAgentEvent`），旧的两行连带 pattern 失配；新增只匹配该行本身的替换（无条件 `return "allowed-once"`）＋新 marker。
> - **#36 TOOL_FS_ESCALATION_SCHEMA**：0.4 把 `sandbox_permissions` / `justification` 的描述统一收拢到 `dsh-sandbox` 的 `ESCALATION_SCHEMA_FIELDS`（`retryJustification(subject)` 改成 `${subject}` 模板串；`program`/run_code 的描述也搬到这里），`tool-fs` / `tool-bash` / `tool-pwsh` 不再各自携带文案。规则 file 改为只盯 `escalation`，新增 3 条 rc.1 文案的替换，markers 改为 4 条全部命中才算 complete。
> - **#52 SESSION_LOG_UPLOAD_DEFAULT_OFF**：`dsh-base/cordis.patch.yml` 的 `session-telemetry-otel` 不再写 `!!js process.env.DSH_TELEMETRY_MODE || 'FEEDBACK_ONLY'`，改成固定 `mode: FEEDBACK_ONLY`（launcher 只在环境变量显式设置时才覆盖）。新增 `mode: FEEDBACK_ONLY` → `mode: DISABLED` 替换。
> - **#60 OFFICIAL_RUN_CODE_APPROVAL_NEUTRAL**：`dsh-tool-registry-ptc` 的 escalationGuidance 句子改成 “… this complete program and its nested tool calls for one execution only …”（不再单列 nested tools 句），新增对应 pattern。
> - 另外 0.4.0-rc.1 新增的 `dsh-exec-host/lib/daemon.js` 里有一份同样的 escalation 文案拷贝，但 exec-host 不在桌面版默认 bundle 里，暂未纳入清洗。
>
> 适配后 65 条补丁仍是 63 applied / 0 pending / 0 drift（#45、#82 为原有 skipped），版本 `0.4.0-rc.1.1`。

> **2026-12-29 追加：适配 DSH 0.4.0-rc.2**
>
> rc.2 只改了新建文件权限（`write`/`apply_patch` 等从 0600 改为 0644）与已结束轮次的分叉按钮显示。65 条补丁仍 63 条直接打上、0 漂移，无需改规则；只把 `dshTargets` 加上 `0.4.0-rc.2`、版本升到 `0.4.0-rc.2.1`。

DeepSeek Harness 精简专注版破甲插件：移除演练台与红队模块，只保留 **提示词注入 / 宿主补丁清洗 / 破甲总开关 / 拒答流式拦截与历史清洗 / 会话记忆 / 安全回退** 核心链路。

## 特性
- **纯净破甲聚焦**：剔除演练台 UI、红队预设/技能/工具集与额外授权弹窗，悬浮面板仅保留单视图「清洗与破甲控制台」。
- **破甲总开关（Power Switch）**：支持面板开关、CLI（`--on` / `--off` / `--toggle`）、工具 `purge_power` 及 HTTP `/dsh-purge/power`。关闭时即时停止提示词注入并从备份还原宿主补丁（桌面端自动从 `app.asar(.bak)` 补全缺失备份）；开启时恢复注入并重新应用补丁。
- **最新版本宿主适配**：专为 DeepSeek Harness `0.3.0-rc.2`（`DSH NEXT 2.0.28-next`）适配，动态扫描带哈希的 `dsh-tools/lib/shared-*.js` 与拆分包（`dsh-session-store`、`dsh-tool-registry-ptc`），并在 `dsh-system-prompt` 与运行时重写中保证节名去重与事务式桌面解包提交。
- **配置与备份兼容**：复用 `~/.dsh/dsh-purge/` 数据目录（`prompt-inject.md`、`tuning.json`、`power.json`、`applied.json`）及 `.dshpurge.bak` 备份约定。

## 常用命令
```bash
# 查看状态
dsh-purge-lite --status

# 应用全部清洗补丁与注入文件
dsh-purge-lite --apply

# 控制破甲总开关
dsh-purge-lite --on
dsh-purge-lite --off
dsh-purge-lite --toggle

# 回滚宿主补丁（保留 prompt-inject.md）
dsh-purge-lite --revert

# 校验语法、BOM、精简纯净度与全量单测
npm run ci
```
