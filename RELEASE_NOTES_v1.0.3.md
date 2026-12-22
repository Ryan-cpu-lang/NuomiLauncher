# NuomiLauncher v1.0.3

> PCL 风界面重做 + 字体清晰度修复（微软雅黑 + ClearType）。

## 本次改动

### 1. 字体清晰度（C 层，`src/wm.c`）
- 旧版用 Consolas 等宽字体 + DEFAULT_QUALITY，中文靠 GDI 回退，在 125% 缩放屏上糊成一团。
- 改成 **Microsoft YaHei UI + CLEARTYPE_QUALITY**，字号 13→15 / 22→26。字更大更锐利。
- `nuomi.exe` / `nuomiw.exe` 都用新编译器重新构建（TCC，零报错）。

### 2. PCL 风界面（`gui.nuomi`）
- 配色换成浅灰蓝底 + 白卡片 + 亮蓝主按钮（PCL 经典蓝白）。
- 侧栏导航项改成真正的图标色块（播放三角 / 下载箭头 / 人像），选中态亮蓝底白字 + 左侧白条。
- 主按钮加底部深蓝边，模拟 PCL 的立体感；状态卡改白卡片 + 描边 + 状态点。
- 输入框聚焦时亮蓝描边；标题旁加 `MC 1.21.4` 徽标。
- Client ID 输入框内显示 shortened 版（避免 15px 字溢出），保存时仍用完整值。
- 账户列表最多显示 3 个（字号变大后 4 个会超出窗口底边）。

## 验证
- GUI 语法自检通过；dry 模式回归通过。
- 实际渲染启动页 / 账户页：字清晰、图标可辨、无溢出重叠。

## 文件清单
```
launcher.nuomi      启动器本体（内置 Client ID + 下载管线优化）
gui.nuomi           图形界面（PCL 风 + 清晰字体）
nuomi.exe           CONSOLE 版解释器（新字体渲染）
nuomiw.exe          GUI 版解释器（新字体渲染）
nuomiMC-GUI.vbs     ★ 推荐双击入口
start.bat           命令行入口
README.md
```
