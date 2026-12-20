# AgySwitcher

轻量级 Windows 本地 Antigravity 账号切换工具。

---

## 特性

- **本地快照**：优先读取 Windows 凭据管理器中的统一凭据目标，兼容旧版目标。快照仅供当前 Windows 用户解密，存放在本机用户目录下的 `.agy-profiles`。
- **删除快照**：在账号卡片点击「删除」并确认，当前客户端登录保留。
- **Gemini 额度**：启动或切换后通过官方 Antigravity CLI（v1.5.22+）以隔离文件令牌存储模式并发查询所有已保存账号的 Gemini 5 小时和周额度，不切换当前登录。外环对应 5 小时，内环对应周额度（剩余 0% 时保留灰色空环并在 12 点方向显示小红点），悬停卡片任意位置可查看各自的重置时间和上次查询时间。未返回的周期显示「暂无数据」。
- **三层启动策略**：
  1. 优先抓取运行中主进程启动参数；
  2. 回退读取桌面 / 开始菜单 / 任务栏 `.lnk` 快捷方式；
  3. 回退默认 `Antigravity.exe` + 自定义附加参数。
- **无界面一键直切**：支持 `--next`（静默轮转到下一个账号并重启客户端）与 `--switch <编号>`，可一键生成桌面与开始菜单快捷方式。
- **高分屏自适应**：支持不同 Windows DPI 缩放比例，支持账号备注与 Gmail 自动识别。

---

## 界面说明

| 区域 | 说明 |
|---|---|
| **顶部工具栏** | 切换账号、生成快捷方式、并发刷新全部已保存账号的 Gemini 额度 |
| **账号卡片** | 查看快照信息，以及编辑、删除或切换账号。蓝色边框标记最近保存或切换的快照 |
| **底部操作区** | 填写备注名后点「保存当前登录为新快照」，将当前登录状态存为一个可切换的快照 |
| **状态栏** | 实时显示操作结果（绿色成功 / 红色错误） |

---

## 使用方式

### 图形界面模式

直接双击 `AgySwitcher.exe`：

1. 在 Antigravity 客户端登录第一个账号后，在工具底部填写**备注名称**并点击「保存当前登录为新快照」；
2. 在客户端退出并登录第二个账号，同样保存快照；
3. 点击账号卡片上的「切换并重启」，或点击顶部「切下一个账号」。
4. 启动或切换后，会通过官方 Antigravity CLI 1.5.22 或以上版本并发查询全部已保存账号（隔离临时文件令牌存储并禁用后台自动更新，不切换当前登录）；也可点击顶部「刷新全部额度」手动刷新。

若旧快照来自使用旧凭据目标的客户端，请在新版 Antigravity 登录对应账号，再重新保存快照。

### 无界面一键切号

点击界面顶部「生成一键快捷方式」，会在桌面与开始菜单生成 `切换下一个 Antigravity 账号.lnk`（参数为 `--next`）。

命令行也可直接调用：

```powershell
AgySwitcher.exe --next
AgySwitcher.exe --switch accountA
```

---

## 本地编译

在 Windows 10 / 11 上使用系统自带 `csc.exe`（.NET Framework 4.x）直接编译：

```powershell
$csc = "$env:windir\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
& $csc /nologo /target:winexe /optimize+ `
    /win32icon:AgySwitcher.ico `
    /out:AgySwitcher.exe `
    /r:System.Windows.Forms.dll `
    /r:System.Drawing.dll `
    /r:System.Security.dll `
    /r:System.Web.Extensions.dll `
    /r:System.Management.dll `
    AgySwitcher.cs
```

---

## 更新日志

### v1.1.4（2026-12-20）

- 支持并发查询全部已保存账号的 Gemini 5 小时与周额度及重置时间（使用 `AGY_CLI_FORCE_FILE_TOKEN_STORAGE=1` 隔离临时目录运行 `agy.exe --no-server usage --json`，不干扰当前登录）。
- 优化悬停提示：从仅圆环扩展至整张账号卡片，调整弹出与停留时长。
- 修复 0% 额度显示为红色满圈的视觉歧义，改为灰色空环 + 12 点钟小红点。
- 为隔离查询子进程设置 `AGY_CLI_DISABLE_AUTO_UPDATE=true` 并预置 `last_check.timestamp`，避免弹出后台更新控制台窗口及临时目录锁残留。
- 顶部按钮文案更新为「刷新全部额度」。

### v1.1.3

- 在每张账号卡片显示该账号最近一次查询的 Gemini 5 小时和周额度，悬停双环查看重置时间。

### v1.1.2

- 修复 GitHub Actions 的源码和输出路径，恢复 Windows 发布包构建。

### v1.1.1

- 支持删除本地快照，保存新快照时兼容 Antigravity 统一凭据目标。
- 使用官方 CLI 查询当前登录的 Gemini 5 小时和周额度。


### v1.1.0（2026-11-26）

- ✨ 新增额度圆环可视化控件（`QuotaRingControl`）：每张账号卡片左侧显示双环进度
- ✨ 新增「刷新额度」按钮：并发查询全部账号的 Gemini 5h / 周额度
- ✨ 圆环悬停 Tooltip 显示详细额度数字与重置时间
- 🗑️ 移除 `build.ps1`（统一改用 csc.exe 直接编译）

### v1.0.0（2026-11-25）

- 🎉 初始发布：账号快照管理、DPAPI 加密、三层启动策略、`--next` / `--switch` 无界面切号、DPI 自适应

---

## 安全与合规声明

- 本工具仅用于在**本机纯手动**切换**本人合法拥有**的账号，不包含任何自动轮询、429 自动切号、第三方代理转发或绕过服务端限制的功能。
- 快照文件采用当前 Windows 用户的 DPAPI 密钥加密，无法跨设备或跨 Windows 用户直接解密。
