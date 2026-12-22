# NuomiLauncher · 用糯米语言写的 Minecraft 启动器

> 纯 Nuomi（糯米语言）实现的 Minecraft 启动器，离线优先，不打包任何游戏文件，
> 全部走 Mojang 官方 Piston API 下载。

```
NuomiLauncher/
├── launcher.nuomi     ← 启动器本体（全部逻辑都在这一个文件里）
├── gui.nuomi          ← 图形界面（自绘窗口：启动/下载/账户登录三页）
├── nuomi.exe          ← 糯米解释器 · CONSOLE 版（命令行模式要看日志时用）
├── nuomiw.exe         ← 糯米解释器 · GUI 版（同一份二进制，双击无黑框）
├── nuomiMC-GUI.vbs    ← ★ 推荐：双击它开图形界面，全程零 cmd 黑框
├── start.bat          ← 命令行入口（纯英文 + GBK + CRLF）
└── README.md
```

> **两个解释器有什么区别？** 跟 Python 的 `python.exe` / `pythonw.exe` 一个套路：
> `nuomiw.exe` 只是把 `nuomi.exe` 的 PE 头子系统字段从 CONSOLE(3) 改成 WINDOWS GUI(2)，
> 代码完全一样（只差 4 字节）。GUI 子系统程序启动时 Windows 不会给它分配控制台窗口，
> 所以双击不弹黑框；而 CLI 模式仍需 `nuomi.exe` 才能看到 `say` / `println` 的日志。
> 生成脚本在 Nuomi 本体的 `tools/make-windowed.py`。

---

## 一、快速开始

### 开图形界面（推荐，无黑框）

**双击 `nuomiMC-GUI.vbs`** 即可，全程没有 cmd 黑框：VBS 由 `wscript.exe`（GUI 宿主）
执行，它再拉起 `nuomiw.exe`（GUI 子系统），两者都不需要控制台窗口。

> 直接双击 `start.bat` 或 `nuomi.exe` 会看到黑框，那是 Windows 给批处理/控制台程序
> 分配的控制台，**不是报错**。想留着看日志就用它们，不想看就用 VBS。

### 命令行模式（需要看下载/登录日志）

```bat
start.bat gui        :: 打开图形界面（从批处理进，会带一个 cmd 窗口）
start.bat dry        :: 只规划，打印 java 启动命令，不下载不启动
start.bat download   :: 下载全部资源（client.jar / 依赖库 / 原生库 / 资源包）
start.bat launch     :: 下载全部资源并启动 Minecraft
start.bat            :: 按 launcher.nuomi 里的 CONFIG 默认值走
```

也可以直接跑解释器：

```bat
nuomi.exe launcher.nuomi
nuomi.exe gui.nuomi
```

> 如果按之前步骤把 `%USERPROFILE%\mc-launcher` 前置到了 PATH，
> 命令行里直接打 `nuomi MC-gui` 也能开图形界面（其它模式：`nuomi MC-start` /
> `nuomi MC-download` / `nuomi MC-dry`）。

> 💡 **为什么子进程也不弹黑框了**：`proc.c` 的 `proc-spawn` 在创建 curl / java /
> powershell / cmd 子进程时统一加了 `CREATE_NO_WINDOW`，输出仍走匿名管道读回。
> 所以即使用 `start.bat download`，下载时也不会一个文件闪一个黑框。

---

## 一-A、图形界面（GUI）

不想敲命令的话，用 GUI 最省事：**双击 `nuomiMC-GUI.vbs`**（无黑框），
或命令行 `start.bat gui` / `nuomi MC-gui`（这两种会带 cmd 窗口）。

界面长这样（自绘窗口，无第三方库）：

- **标题栏**：`Nuomi MC Launcher` + 版本号
- **玩家名输入框**：点一下就能打字，最多 16 字，`Backspace` 删除；不再预填任何名字，空着会显示占位提示「输入玩家名…」，请自己输入
- **启动游戏** 按钮：下载全部资源并启动 Minecraft
- **下载资源** 按钮：只下载，不启动
- **状态文字** + **进度条**：显示后台任务进行到哪（库 N/total、资源 N/total）
- **账户登录** 页（侧栏第三项）：微软 / LittleSkin 登录、client_id 设置、已登录账户一键切换
- `Esc` 或点窗口右上角 `X` 退出

> 按钮采用**二次确认**：点一下变亮显示「确认启动?」，再点一次才真正执行；点别处会取消，防止误触下载。

> 💡 后端其实是 `launcher.nuomi`（CLI）。GUI 用 `cmd /c start /min` 异步拉起
> **`nuomiw.exe`**（GUI 版，后台不再弹黑框），进度写进
> `%USERPROFILE%/.nuomi-mc/gui_progress.txt`，GUI 轮询显示——
> 所以主窗口的消息循环不会卡住。麻烦的是 Java 仍要在 PATH 里（见下方提醒）。

> ⚠️ **需要自备 Java**：`java` 要在 PATH 里（装 JRE/JDK 都行）。
> 想指定路径就改 `launcher.nuomi` 里的 `JAVA_CMD`。

---

## 二、配置项（都在 `launcher.nuomi` 顶部的 CONFIG 区）

| 变量 | 默认值 | 说明 |
|---|---|---|
| `TARGET_VERSION` | `1.21.4` | 要启动的版本（Piston 上真实存在的版本号） |
| `USERNAME` | `Player` | 离线玩家名（默认占位名，可改这里或用 `NUOMI_USERNAME` 环境变量覆盖） |
| `RAM_MB` | `2048` | 堆内存上限（`-Xmx`） |
| `JAVA_CMD` | `java` | java 可执行文件 |
| `OS` | `windows` | `windows` / `linux` / `osx`，用于规则匹配 |
| `ARCH` | `x86_64` | `x86_64` / `x86` / `arm64` |
| `DOWNLOAD_ASSETS` | `true` | 是否下载资源包（贴图/音效，约 420 MB） |
| `USE_CURL_PARALLEL` | `true` | 资源包是否用 `curl --parallel` 批量下载（提速关键，详见「九、已知限制」） |
| `PARALLEL_MAX` | `24` | curl 并发数；网络好可上 50，慢网降到 8~16 |
| `DRY_RUN` / `LAUNCH?` | `true` / `true` | 兜底模式，一般用 `NUOMI_MODE` 环境变量代替 |

环境变量 `NUOMI_MODE` 可以临时覆盖 `DRY_RUN` / `LAUNCH?`，`start.bat` 就是靠它切换模式的。

---

## 三、文件放哪

| 内容 | 路径 |
|---|---|
| 根目录 | `%USERPROFILE%/.nuomi-mc`（Linux/macOS 是 `~/.nuomi-mc`） |
| client.jar | `.nuomi-mc/versions/<版本>/<版本>.jar` |
| 依赖库 | `.nuomi-mc/libraries/<maven 路径>.jar` |
| 原生库解压 | `.nuomi-mc/instances/<版本>/natives/` |
| 资源包 | `.nuomi-mc/assets/objects/<前2位>/<sha1>` |

> 顶部的 `BASE_DIR` 改成别的路径即可换位置。

---

## 四、它做了什么（管线）

1. **拉版本清单** → `piston-meta.mojang.com/mc/game/version_manifest_v2.json`
2. **拉版本元数据** → 拿到 `client.jar` 的地址/sha1、依赖库列表、资源索引地址
3. **按平台过滤依赖**（见下节，这是最容易踩坑的地方）
4. **拉资源索引** → 统计要下多少个资源对象
5. **下载 + SHA1 校验** → 已有且校验通过就跳过
6. **解压原生库** → `unzip` 到 `natives/`
7. **拼 JVM 参数** → 用元数据里的 `arguments.jvm` / `arguments.game`，
   过滤规则 + 替换 `${...}` 占位符
8. **启动 java**

---

## 五、平台过滤规则（最容易踩坑的地方）

Mojang 的 `rules` 语义，**必须严格按这个来**，否则会把 linux/macOS 的库
塞进 Windows 的 classpath：

- 规则里带 `os` 且和本机不匹配 → 这条规则**不适用**
- 在**适用**的规则里，**最后一条**的 `action` 决定去留
- `rules` 列表非空但一条都不适用 → **排除**
- 完全没有 `rules` → **包含**
- 带 `features` 条件的规则 → 离线模式没有特性开关，**不适用**
  （1.21.4 的 `--demo`、`--quickPlay*` 全挂在 features 上，不处理会把
  `${quickPlayPath}` 这种占位符直接塞进启动命令）

**原生库的判定**（1.19 起变了）：

- 旧写法（1.19 前）：`lib.natives.<os>` → `downloads.classifiers` 的键
- 新写法（1.19+）：`name` 带 classifier，如 `org.lwjgl:lwjgl:3.3.3:natives-windows`
  - 平台靠 classifier 里的 `windows`/`linux`/`macos` 判断
  - 架构靠后缀：`-x86_64` / `-arm64`(`-aarch_64`) / `-x86`
  - 没有架构后缀 = 64 位（`natives-windows` 是 x86_64，
    `natives-windows-x86` 才是 32 位）

> ⚠️ **`rules` 区分不出 x86 / x86_64 / arm64**，必须靠 classifier 后缀。
> 这是 1.21.4 上 25 条 windows 规则里混着 3 种架构的原因。

---

## 六、两个容易踩的坑（都已在代码里处理）

### 1. classpath 分隔符

Windows 是 **`;`**，不是 `/`。用 `/` 会直接
`ClassNotFoundException: net.minecraft.client.main.Main`。

### 2. 原生库 jar 必须在 classpath 上

LWJGL 3.3 的 `SharedLibraryLoader` 是**从 classpath 资源里找**
`windows/x64/org/lwjgl/*.dll` 自己解压的。
所以原生库 jar 不能只解压到 `natives/`，**还得同时进 classpath**。

---

## 七、给 Nuomi 加的原生函数

这个启动器用到了几个 Nuomi 本来没有的原生函数，都加在 Nuomi 仓库里了：

| 函数 | 作用 | 文件 |
|---|---|---|
| `sha1-string` / `sha1-file` | SHA1 校验 | `src/sha1.c` |
| `unzip` | 解压 zip/jar（自带 deflate 解码器，无 zlib 依赖） | `src/zip.c` |
| `str-split` / `str-replace` | 字符串切分/替换 | `src/strutil.c` |
| `getenv` | 读环境变量（用来定位用户主目录） | `src/native.c` |
| `to-number` | 字符串转数字（GUI 进度条用） | `src/native.c` |
| `window-click` | 取鼠标左键点击坐标（队列，返回 `x*100000+y`） | `src/wm.c` |
| `window-char` | 取键盘输入字符（UTF-8，队列） | `src/wm.c` |

Nuomi 重新编译：

```bat
cd ..\nuomi-lang
build.bat
```

> ⚠️ **`(home)` 不是"取主目录"**！它是「光标复位 + 隐藏光标」的终端指令，
> 恒返回 nil。主目录要用 `(getenv "USERPROFILE")`（Windows）
> 或 `(getenv "HOME")`（其它平台）。

---

## 八、账户登录（微软 / LittleSkin / 离线）

启动器支持三种账户，**登录后启动游戏会自动带上对应账号**，不用再手填玩家名。
在 GUI 侧栏点「账户登录」进入，或直接用命令行模式：

```bat
set NUOMI_MODE=auth-ms          && nuomi.exe launcher.nuomi   :: 微软设备码登录
set NUOMI_MODE=auth-refresh     && nuomi.exe launcher.nuomi   :: 按当前账户类型静默续期(微软 / LittleSkin)
set NUOMI_MODE=auth-littleskin  && nuomi.exe launcher.nuomi   :: LittleSkin 外置登录
```

### 8.1 微软账号（正版）

登录本来就是**标准 OAuth 2.0**，分三段：

| 环节 | 标准 | 说明 |
|---|---|---|
| 首次登录 | Device Authorization Grant（RFC 8628，设备码流） | 点「使用微软账号登录」→ 自动开浏览器 → 设备码**自动复制到剪贴板**，直接 Ctrl+V → 按服务端 `interval` 轮询；`slow_down` 自动降速，拒绝授权 / 过期 / 无效码都给具体原因 |
| 续期 | Refresh Token（RFC 6749 §6） | 点主按钮右边的「**刷新**」，用存下来的 refresh token 静默换新令牌，**不开浏览器**；响应没带新 refresh token 时沿用旧的，不会把续期能力覆盖掉。LittleSkin 账户的同名按钮走 Yggdrasil `/refresh`，见 8.2 |
| 换游戏令牌 | Xbox Live / XSTS / Minecraft Services | XBL → XSTS → `login_with_xbox` → 取 MC profile；XSTS 的 `XErr` 错误码已翻成中文提示 |

> 💡 **关于「换成 OAuth2 授权码流 + PKCE」**：技术上可行，但 Azure 应用要额外注册
> `http://localhost:<端口>/callback` 回环 URI，还得起一个本地 HTTP 监听器（Nuomi 没有 server
> 原语，得借 PowerShell / Python 临时起）；换来的收益只是省掉「粘贴设备码」一步，
> 而**下面两道门槛一点没少**。所以目前保留设备码流，把力气花在续期和报错上。
> 表单提交全部走 `curl --data-urlencode`（token 里的 `+ / =` 不会被误当表单语法切开）。

> ⚠️ **门槛零（2026-11-05 实测）：个人微软账号必须先有一个 Microsoft Entra 目录（租户）**。
> 微软自 **2024 年 6 月**起要求「所有应用必须注册在目录里」，取消了过去「只关联个人账号、
> 不属于任何目录」的注册方式。只用个人 Microsoft 账号（买 MC 的那个）登录 Azure 门户，
> 点「新注册」会被直接拦下：`在目录外部创建应用程序的功能已被弃用`；
> 进 Entra 管理中心还会报 `AADSTS16000 ... account does not exist in tenant 'Microsoft Services'`，
> 用户数 / 应用数全是 0。换浏览器或重新登录都无效。
> 解决：① 优先用已有的工作 / 学校账号，或请某个租户的管理员把你加为成员（**免费、不用绑卡**）；
> ② 否则注册 <https://azure.microsoft.com/free> 免费账号，会自动生成 Entra ID Free 租户并让你成为
> 全局管理员，**应用注册永久免费**，但微软会要**手机号 + 信用卡做身份验证**（临时预授权、不扣费，
> 需实体卡）。M365 开发人员计划 2026 年资格已收紧，纯个人通常显示「不符合资格」；
> External ID 30 天试用租户不要卡但到期删除，client_id 会跟着失效，只适合临时验证。
> 详见操作卡 [`azure-appid-guide.html`](https://ryan-cpu-lang.github.io/azure-appid-guide.html) 的 ⓪ 节。

> ✅ **v1.0.2 起已内置一个可用的 Microsoft Client ID，微软登录开箱即用，不用自己注册 Azure 应用**。
> 早期各开源启动器共用的公共 ID `00000000402b5328` 已被微软移除（2026-11-05 实测
> `AADSTS700016 unauthorized_client`）；本项目内置的是作者自己注册的应用，不是借用的官方/别家 ID。
> 想换成自己的应用（例如已过 Mojang 白名单的），按下面 8 步注册后粘贴保存即可覆盖内置值。

> ⚠️ **门槛零 + 门槛一只在「想用自己的 client_id」时才需要**：
> 个人微软账号要先有一个 Microsoft Entra 目录（租户），应用注册本身免费，前提是已过门槛零：

1. 打开 <https://portal.azure.com> 登录，右上角头像确认「当前目录」是 `xxx.onmicrosoft.com` 的真实租户（不是纯 GUID 的隐式目录）
2. 搜索并进入 **Microsoft Entra ID** → 左侧 **App registrations** → **New registration**
3. Name 填 `NuomiLauncher` 之类（**别含** Mojang / Minecraft / Microsoft / Live / Xbox / Discord / Hypixel，Mojang 审核会因命名打回）
4. **Supported account types** 选 **Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)** —— 也就是要包含「个人 Microsoft 账户」；选「Personal Microsoft accounts only」也行，**不能**选「仅此组织目录」
5. Redirect URI 留空，点 **Register**（设备码流不需要回调）
6. 创建后进应用的 **Authentication** 页，找到 **Allow public client flows**，把它设为 **Yes**（设备码流必需，否则仍会报 unauthorized_client），记得保存
7. 回到 **Overview**，抄下两个 UUID：**Application (client) ID**（启动器要填的）和 **Directory (tenant) ID**（Mojang 审核表必填）。别拿成 Object ID
8. 把 client ID 粘贴到启动器「账户登录」页的 **微软 client_id** 输入框，点「保存」

> 📘 **端到端图文教程（玩家向，照着点就能登）**：<https://ryan-cpu-lang.github.io/ms-login-tutorial.html>（官网，始终最新）。
> 📖 应用注册每一步按钮位置和表单模板的详细图文卡：<https://ryan-cpu-lang.github.io/azure-appid-guide.html>

配置存在 `%USERPROFILE%/.nuomi-mc/ms_client_id.txt`，填一次即可，之后不用再管；
**不填则直接用 v1.0.2 内置的 ID**（账户页输入框里能看到）。
启动参数会带 `--clientId` / `--xuid` / `--userType msa` / `--accessToken`。

> ⚠️ **门槛二：新应用还要过 Mojang 白名单审批**。
> 新注册的 Azure 应用默认无权调用 Minecraft Java API，`login_with_xbox` 会返回
> 403 `Invalid app registration`。需到 <https://aka.ms/mce-reviewappid> 提交
> 「AppID Review」表单，**每周审一批**，重复提交不会更快。表单共 9 项，除第 9 项可留空外都要填：
>
> | # | 字段 | 填什么 |
> |---|---|---|
> | 1 | 已阅读 EULA 与使用指南 | Yes（<http://aka.ms/mcusageguidelines>） |
> | 2 | Contact Information | 注册 Azure 应用时用的微软账号邮箱（官方会与 Azure 门户交叉核对） |
> | 3 | What type of request | New AppID for Approval |
> | 4 | Application Name | 与 Azure 里一致，且不含 Mojang/Minecraft/Microsoft/Live/Xbox/Discord/Hypixel |
> | 5 | Application ID | Overview 里的 Application (client) ID，一次只提交一个 |
> | 6 | Tenant ID | Overview 里的 **Directory (tenant) ID**，新应用必填 |
> | 7 | Associated website or domain | `https://github.com/Ryan-cpu-lang/NuomiLauncher` |
> | 8 | Justification | 说明这是开源非商业启动器、**完整走正版认证并验证游戏所有权、不绕过任何校验**（英文模板见操作卡） |
> | 9 | Any other information | 留空 / N/A |
>
> 官方明确要求「应用必须验证游戏所有权、并在进入游戏前要求认证」，绕过正版验证的一律不批；
> 本启动器走完整正版链路，符合该要求。这一关换任何 OAuth 2.0 流程都绕不过去，也不是代码问题。
> **注意**：自己的 Directory (tenant) ID 只给审核表用，代码里固定的 `consumers` 端点不要改。
> 在批下来之前，LittleSkin 外置登录（8.2）或离线模式可正常使用。

> 小提示：即使不登录，离线模式照样能玩单机；正版验证只在进正版服务器时需要。

### 8.2 LittleSkin（外置登录 / Yggdrasil）

填**角色名 + 密码**，点「登录 LittleSkin」。密码以 `*` 遮盖，且**不会保存到磁盘**：
GUI 只把它写进一个临时凭据文件，后台子进程读完立刻删除。

登录成功后启动参数会追加：

```
--authServer https://littleskin.cn/api/yggdrasil/authserver
--sessionServer https://littleskin.cn/api/yggdrasil/sessionserver
```

> LittleSkin 的认证接口现在要求请求体带 `agent` 对象（`{"name":"Minecraft","version":1}`），
> 少了会返回 400 `agent must be an object` —— 启动器已经带上了。

#### 静默续期（不用重输密码）

登录时会自己生成一个 `clientToken` 并跟着账户一起保存；登录按钮右边的「**刷新**」会调
Yggdrasil `/refresh` 换一枚新的 `accessToken`，**不开浏览器、不用再输密码**。
`auth-refresh` 命令会按当前账户类型自动分流：微软走 OAuth `refresh_token`，
LittleSkin 走 `/refresh`，离线账户直接提示不用刷新。

令牌过期（改密码、异地登录、服务端作废）时会给具体中文原因，例如
「登录已过期，请重新输入密码登录一次」「账号或密码错误（用户名请填 LittleSkin 角色名）」，
不再一律显示一串英文异常类名。**旧版账户**（第 7 列是 `0`、没存 clientToken）会提示
重新登录一次以升级，之后就能一直用刷新。

> 登录请求体走 `curl -d @文件` 传递，密码里的 `"`、`\` 会先做 JSON 转义：
> 以前这类密码会把命令行和请求体一起拼坏，登录莫名其妙失败，现已修复。

#### 多个角色怎么切

LittleSkin 一个账号下可以有多个角色，**分别用各自的角色名 + 密码登录一次**即可，
两个账户都会出现在「已登录账户」列表里，点一下就切换（启动参数会带对应 UUID 与令牌）。
比如先用角色 A 登录、再用角色 B 登录，之后在列表里来回点就行，不用反复输密码。

#### 排错速查

| 现象 | 原因 / 处理 |
|---|---|
| 「账号或密码错误」 | 用户名要填 **LittleSkin 角色名**；也可试邮箱（取决于账号设置） |
| 「登录已过期」 | 点「刷新」；仍失败就重新输入密码登录一次 |
| 「该账户是旧格式(缺 clientToken)」 | 老版本存的账户，重新登录一次即可 |
| 进服务器提示会话无效 | 令牌被服务端作废，点「刷新」，不行再重登 |
| `agent must be an object` | 不该再出现；若出现说明接口又变了，请反馈 |

### 8.3 账户存储与切换

| 文件 | 内容 |
|---|---|
| `.nuomi-mc/accounts.txt` | TAB 分隔 7 列：`type/name/uuid/token/extra1/extra2/extra3`。第 7 列微软恒为 `0`，LittleSkin 存 `clientToken`（`/refresh` 必需） |
| `.nuomi-mc/account_current.txt` | 当前选中的账户 uuid |
| `.nuomi-mc/.auth_result.txt` | 登录状态回传：`pending\|code\|uri` / `ok\|name\|uuid` / `error\|msg` |
| `.nuomi-mc/ms_client_id.txt` | 你自己的 Azure client_id |

GUI 账户页下方的「已登录账户」列表，点一下就能切换当前账户。

### 8.4 离线模式（不登录时）

- UUID 每次随机生成（v4），token 随机 40 位十六进制 → **每次启动都是"新账号"**
- 皮肤是默认的 Steve/Alex，进不去正版服务器
- 单机存档完全正常

---

## 九、已知限制

- 只支持 **Java 版**，不支持基岩版
- 不支持 Mod / Fabric / Forge（要加的话得自己解析 profiles JSON）
- **资源包下载（已优化提速）**：4039 个资源对象，早期串行约 1 个/秒 → 全量 ~1 小时；
  也试过 Nuomi 自带并发（`http-download-many`），**实测反而慢 4 倍**（WinINet 全局锁串行化）。
  现在改用 **Windows 自带的 `curl.exe --parallel`** 批量下载（默认并发 24），
  下载完再逐个 SHA1 校验，**失败项自动重新生成清单重试一次**。
  实测：全量（client.jar + 59 库 + 9 原生库 + 4039 资源）一次拉完约 **4 分半钟**、资源零失败；
  而早期串行仅资源就要 ~1 小时，提速接近一个数量级。
  - 嫌慢/网络差：调 `launcher.nuomi` 里的 `PARALLEL_MAX`（网络好可上 50，慢网降到 8~16）
  - 彻底不要资源包：把 `DOWNLOAD_ASSETS` 改成 `false`
    （缺资源只有贴图/音效报错，**游戏照样能进主菜单**）
- 不支持多实例切换（但**支持多账户切换**，见第八节）
- 离线模式每次启动都是新 UUID（皮肤只有默认 Steve/Alex）；登录后使用真实账户
- 微软登录 v1.0.2 起**内置 client_id，开箱即用**（见 8.1）；想换成自己的应用仍可注册后覆盖。
  注意：**换新 client_id 还需通过 Mojang 的 App ID 人工审核**
  （<https://aka.ms/mce-reviewappid>）才能登录成功，内置 ID 已完成这一步。
