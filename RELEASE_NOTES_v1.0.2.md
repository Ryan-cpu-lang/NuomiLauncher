# NuomiLauncher v1.0.2

> 界面深色精致化重做 + 内置 Microsoft Client ID（微软登录开箱即用）+ 下载管线二次优化。

## 快速开始

双击 **`nuomiMC-GUI.vbs`** 打开图形界面（零黑框）。想看下载/登录日志就用 `start.bat download` 等命令行模式。

---

## 本次改动

### 1. 界面深色精致化（`gui.nuomi`）

- 配色换成深蓝灰分层：主区 / 侧栏 / 卡片 / 面板 / 描边各自独立，克制的靛蓝强调色 + 青色点缀。
- 侧栏导航改为极简圆点 + 文字，选中态用柔和底色与左侧细强调条，去掉了原先的几何拼贴图标。
- 输入框聚焦时加一圈微光晕（两层色块模拟，无透明度依赖）；主按钮去掉塑料高光条，改成纯色 + 底部细边。
- 状态卡左侧换成状态圆点（空闲青 / 忙碌或待确认琥珀），进度条改为细条，上方独立一行显示阶段、数量与百分比。
- 标题右侧加 `MC 1.21.4` 版本徽标，底部版本卡改细边框。
- 全部文字按实测字形尺寸重新居中（13px 中文约 12.8px/字），不再偏上偏左。

### 2. 内置 Client ID（微软登录免注册）

- v1.0.1 及更早要求用户自己注册 Azure 应用并填 client_id；公共 ID `00000000402b5328` 已被微软下架。
- v1.0.2 内置作者自己注册、已过 Mojang AppID 审核的 Client ID：打开账户页即可点「使用微软账号登录」，无需注册、无需填表。
- 想换成自己的应用：在账户页粘贴自己的 Application (client) ID 并点「保存」，写入
  `%USERPROFILE%/.nuomi-mc/ms_client_id.txt`，之后优先用你自己的（新 ID 仍需自己过 Mojang 审核）。
- 清空输入框再保存即恢复内置 ID。

### 3. 下载 / 校验管线二次优化（`launcher.nuomi`）

- `fetch-file` 加本地缓存预检：文件已存在且 SHA1 匹配就跳过下载，重复运行不再全量重拉。
- `build-asset-cfg` 只把缺失的资源对象写进 curl 清单，全部存在时直接跳过下载、只做校验。
- 依赖库 / 原生库新增并行通道 `download-descs-parallel`，与资源对象共享 `curl --parallel`。
- `json-body?` 改为首尾双端校验（先跳过空白再判断 `{`/`[` 与 `}`/`]`），挡住 BMCLAPI 偶发的截断响应 / HTML 警告页，避免 `json-parse` 直接崩掉脚本。
- 实测：二次运行 `download` 从首次全量约 24 分钟降到 **26 秒**（全部命中缓存，只做校验，零失败）。

---

## 验证记录

- `gui.nuomi` / `launcher.nuomi` 括号配平检查 + `NUOMI_GUI_TEST=1` 语法自检通过。
- 实际渲染并逐像素核对：启动页、下载页、二次确认（琥珀）、忙碌进度、账户页、登录中提示、双行错误提示 —— 无溢出、无重叠。
- 干净用户目录（无 `ms_client_id.txt`）下账户页正确显示内置 ID；本地有文件时优先显示自己的 ID。
- `dry` 模式回归通过；下载管线二次运行 26 秒、零失败。

## 文件清单

```
launcher.nuomi      启动器本体（内置 Client ID + 下载管线优化）
gui.nuomi           图形界面（深色精致化 + 内置 Client ID 显示）
nuomi.exe           CONSOLE 版解释器（CLI / 日志 / REPL）
nuomiw.exe          GUI 版解释器（双击无黑框）
nuomiMC-GUI.vbs     ★ 推荐双击入口
start.bat           命令行入口（gui / dry / download / launch）
README.md
```

> v1.0.1 用户：直接下载本页全部文件覆盖到原目录即可，`%USERPROFILE%/.nuomi-mc/` 下的账户与配置不受影响。

---

## v1.0.2 热修（同日追加，覆盖 Release 资产）

> 用户实测反馈两点：① 点微软登录弹「Windows 找不到文件 \\https://www.microsoft.com/link\\」；
> ② 点登录后 GUI 窗口标题变「N（未响应）」。两处都已修复并覆盖到同一 Release 的资产。

- **浏览器打开失败**：原先用系统 shell 的 start 拼接命令行时，`buildCmdLine` 会把 URL 外层引号转义成反斜杠+引号，
  而 shell 层不认 CRT 的转义，把 URL 当成文件路径 → 弹「找不到文件」。改用系统 ShellExecute 入口
  直接打开 URL，绕开引号解析。
- **GUI 未响应**：`proc-run` 是同步阻塞的（要等管道 EOF），而 start 拉起的后台进程继承了
  管道写端，父进程永远等不到 EOF → GUI 主线程卡死。两处后台启动（`spawn` / `spawn-auth`）
  和打开浏览器都改成非阻塞启动 + 立刻释放句柄。
- 实测：点登录按钮后 GUI 通过 SendMessageTimeout 探测 0.01 秒响应（修复前卡死）；
  后台 `nuomiw.exe` 正常拉起；`auth-ms` 全流程走到设备码阶段，`auth_result.txt` 正常写入
  `pending|CODE|https://www.microsoft.com/link`，不再弹「找不到文件」。

