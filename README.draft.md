<div align="center">

<img src="docs/logo.png" alt="DesktopFences" width="120">

# 桌面围栏 · DesktopFences

**把桌面文件按类型收进围栏面板，桌面只留干净的格子。**
**存放位置、文件类型，全都自己定。**

[![release](https://img.shields.io/badge/release-v1.0.1-2b74d1?style=for-the-badge)](../../releases)
[![platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge)](.)
[![size](https://img.shields.io/badge/size-499%20KB-3fb950?style=for-the-badge)](.)
[![language](https://img.shields.io/badge/language-Rust-DEA584?style=for-the-badge)](.)
[![deps](https://img.shields.io/badge/dependencies-0-3fb950?style=for-the-badge)](.)

零第三方依赖 · 单文件 499 KB · 拷贝即用

[下载](#下载) · [使用](#使用) · [构建](#从源码构建) · [配置](#配置)

</div>

---

## 关于

桌面围栏是一个 Windows 桌面分区工具。
它在屏幕上画几个半透明格子，把桌面文件按扩展名收进去。
新文件落地后自动归位，桌面本身保持空白。
每个格子可指定自己的存放目录与收取类型。
程序是单个 exe，不装服务、不联网，只在开机自启时写注册表。

---

## 下载

### 拿成品

**方式 A（最快）**：打开 [`dist/DesktopFences.exe`](./dist/DesktopFences.exe)，点 **Download raw file**。
**方式 B**：到 **[Releases](../../releases)** 下载最新版里的 `DesktopFences.exe`。两个地址是同一个文件。

### 换台电脑运行

把 exe 拷过去，双击就行。

| 项 | 要求 |
|---|---|
| 系统 | Windows 10（1607+）/ Windows 11，x64 |
| 安装 | 不需要 |
| 运行库 | 不需要，C 运行时已静态链接 |
| 联网 | 不需要 |
| 权限 | 普通用户即可；收纳公共桌面需管理员 |
| 首次运行 | 自动建 `%USERPROFILE%\DesktopFences\桌面收纳` 与配置文件 |

配置存的是绝对路径。换机器后路径失效，程序按围栏名自动重建目录。

### 依赖的 DLL

`objdump -p DesktopFences.exe` 可复现：只有 `KERNEL32`、`USER32`、`GDI32`、`SHELL32`、`ole32`、`ADVAPI32`、`ntdll`、`WS2_32`，加 Windows 10+ 自带的 UCRT 系列。

没有 `libgcc_s_seh-1.dll`，也没有 `libwinpthread.dll`。构建开了 `crt-static`，C 运行时已链进 exe。Windows 7 / 8.1 需装一次 [KB2999226](https://support.microsoft.com/help/2999226)。

---

## 使用

### 快速上手

1. 双击 `DesktopFences.exe`，屏幕右侧出现一个围栏面板。
2. 往桌面新建一个 Word、PDF 或图片，约 1.5 秒内它被移进围栏。
3. 想改存放位置或文件类型：右键围栏 → **围栏属性…**
4. 想把已有文件也收进来：右键围栏 → **整理桌面到围栏…**
5. 收错了：托盘图标 → **撤销上次整理**，整批还原。

### 围栏右键菜单

| 项 | 作用 |
|---|---|
| 折叠 / 展开围栏 | 收起或展开面板 |
| 锁定 / 解锁位置 | 锁住后不能拖动 |
| 排列桌面图标 | 只改图标位置，不动文件 |
| 整理桌面到围栏… | 把桌面上已有的文件收进来 |
| 新建围栏 | 从零指定目录与类型 |
| 围栏属性… | 改名称、目录、类型、列数 |
| 删除围栏… | 三个选项，见下文 |
| 隐藏所有围栏 / 退出 | 整体开关 |

### 文件右键菜单

打开、在资源管理器中显示、放回原位置、移回桌面、删除到回收站。

**放回原位置**读的是搬运日志，能精确还原到进围栏前的位置。

### 托盘菜单

右键右下角托盘图标：显示 / 隐藏围栏、边缘 Dock、锁定全部、隐藏桌面图标、新建围栏、整理、撤销、设置、开机自启、退出。

### 搜索

点围栏标题栏右侧的**搜索**，输入关键字即时筛选文件名。按 `Esc` 关闭。

### 设置

托盘 → **设置…**：界面语言（中文 / English）、开机自启、隐藏桌面图标、是否收纳文件夹。

语言切换即时生效，字符串编在 exe 里，不依赖语言包文件。

### 围栏属性

右键围栏 → **围栏属性…**，可改四项：

| 项 | 说明 |
|---|---|
| 名称 | 标题栏显示的名字 |
| 存放目录 | 分类后的文件放哪里，点「浏览…」任选 |
| 文件类型 | 收哪些扩展名，逗号分隔，如 `pdf,docx,png` |
| 每行图标数 | 面板一行放几个 |

文件类型留空表示该围栏不自动收纳。
例：只收 PDF 和 Word → 填 `pdf,docx,doc`。

改完点确定立即生效，归位监听按新规则重启。

### 删除围栏

右键围栏 → **删除围栏…**，三个选项，文件绝不静默丢失：

| 选项 | 行为 |
|---|---|
| 是 | 文件放回桌面，再删面板 |
| 否 | 只删面板，文件留在原目录 |
| 取消 | 什么都不做 |

### 规则什么时候生效

| 文件状态 | 会不会被收 |
|---|---|
| 程序运行后新落地的文件 | 按规则自动收 |
| 程序启动前已有的文件 | 不追溯，需手动「整理桌面到围栏…」 |
| 扩展名不在规则里的文件 | 不碰 |

改规则只影响后续新事件，不会重排桌面上已有的文件。

---

---

## 配置

文件：`%APPDATA%\DesktopFences\config.ini`。可手改，重启生效。

写入用临时文件 + `MoveFileEx` 原子替换。某一行写坏只丢一个字段，不会整份失效。

### `[global]`

| 键 | 默认 | 说明 |
|---|---|---|
| `lang` | `zh` | 界面语言 `zh` / `en` |
| `hide_desktop_icons` | `1` | 隐藏系统桌面图标 |
| `icon_policy` | `auto` | `auto` 主动维持隐藏；`respect` 只跟随，不跟用户抢 |
| `include_dirs` | `1` | 桌面文件夹是否收纳 |
| `classify_lnk` | `0` | 快捷方式是否收纳，建议保持 0 |
| `autostart` | `0` | 开机自启 |
| `dry_run` | `0` | 试运行：只写日志，不移动文件 |
| `opacity` | `0.78` | 面板不透明度，范围 0.15–1.0 |
| `drag_mode` | `dropfiles` | 拖入实现：`dropfiles` 稳定；`ole` 有悬停高亮 |
| `dock_mode` | `0` | 边缘 Dock 开关（见「已知边界」） |
| `dock_edge` | `right` | `right` / `left` / `top` |
| `hotkey` | `Ctrl+Alt+F` | 保留键位（见「已知边界」） |
| `first_run_done` | `0` | 首次运行向导是否已完成 |

### `[fence.N]`

每个围栏一节，`N` 是编号。

| 键 | 默认 | 说明 |
|---|---|---|
| `name` | `桌面收纳` | 围栏名 |
| `dir` | 围栏名目录 | 存放目录，绝对路径 |
| `rules` | 内置清单 | 收取的扩展名，逗号分隔 |
| `x` `y` `w` `h` | 主屏右侧 | 位置与尺寸，物理像素 |
| `h_expanded` | 同 `h` | 展开后的高度 |
| `cols` | `6` | 每行图标数，1–12 |
| `opacity` | `0.82` | 单围栏不透明度 |
| `collapsed` | `0` | 是否折叠 |
| `locked` | `0` | 是否锁定位置 |
| `snap` | `0` | 吸附对齐 |
| `sort` | `mtime` | 排序 `mtime` / `name` / `ext` / `manual` |
| `color` | `#2F3442` | 面板底色 |

配置里存的是物理像素。默认尺寸按 DPI 放大，否则 150% 缩放下会挤。

---

## 从源码构建

### 工具链

```bash
# 1. Rust，GNU 工具链（不是 MSVC）
rustup toolchain install stable-x86_64-pc-windows-gnu
rustup default stable-x86_64-pc-windows-gnu
rustup target add x86_64-pc-windows-gnu
```

还需要 MinGW-w64 的 `gcc`、`ar`、`windres`：

```bash
# MSYS2
pacman -S mingw-w64-x86_64-gcc

# 或便携版：解压后把 mingw64\bin 加进 PATH
```

`build.rs` 会用 `windres` 把 `app.rc`（图标、manifest）编成 COFF 对象再链进 exe。
找不到时按 `WINDRES` 环境变量 → 带前缀名 → 裸名依次查找。

### 编译

```bash
cargo build --release
# 产物：target/x86_64-pc-windows-gnu/release/DesktopFences.exe
```

`.cargo/config.toml` 已固定目标与静态 C 运行时：

```toml
[target.x86_64-pc-windows-gnu]
rustflags = ["-C", "target-feature=+crt-static"]
linker = "x86_64-w64-mingw32-gcc"
```

不想依赖 PATH，就把 `linker` / `ar` 改成绝对路径。
源码里不含任何本机绝对路径，换机器只需工具链在 PATH 里。

### 验证产物可移植

```bash
objdump -p target/x86_64-pc-windows-gnu/release/DesktopFences.exe | grep "DLL Name"
```

输出应当只有系统 DLL。若出现 `libgcc` / `libwinpthread` / `msvcr`，说明 `crt-static` 没生效。

Release 配置：`opt-level = "z"`、`lto = true`、`codegen-units = 1`、`strip = true`、`panic = "abort"`。
五项一起把体积压到 499 KB。

---

## 目录结构

```
src/
  main.rs         入口、消息循环、菜单、整理/撤销/删除围栏
  fence_ui.rs     围栏窗口：自绘面板、图标网格、搜索、拖拽
  classify.rs     桌面监听、写完判定、文件归位
  config.rs       INI 读写、围栏定义、路径重映射
  journal.rs      搬运日志（TSV），支撑撤销与放回原位
  icons.rs        图标缓存，避免重复 stat
  shell.rs        桌面图标显隐、ShellExecute
  gfx.rs          分层窗口画布、圆角矩形、文字排版
  winapi.rs       手写 Win32 绑定，1026 行
  i18n.rs         中英文案表，编进 exe
  fence_dlg.rs    围栏属性对话框
  settings_ui.rs  设置窗口
  tray.rs         托盘图标与菜单
  drop.rs         文件拖入
build.rs          用 windres 嵌入图标与 manifest
```

---

## 设计要点

**为什么零依赖。** 只用 Win32 API，不引任何 crate。产物 499 KB，依赖面小，换机器不带运行时。代价是 `winapi.rs` 手写 1026 行声明。

**为什么是移动不是复制。** 同盘走 `rename`，只改目录项，不读写文件内容。跨盘退化为复制加删原件，文件夹跨盘直接跳过。

**怎么判断文件写完了。** 三条一起用：连续 1.2 秒无新事件；用「拒绝其他写者」的共享模式开一次文件，返回 `ERROR_SHARING_VIOLATION` 说明还在被写；占用超过 60 秒就放弃，文件留在桌面，绝不硬搬。

**不碰哪些文件。** 下载中的 `.crdownload` / `.part`、`~$` 临时文件、带隐藏或系统属性的文件、快捷方式（默认）。

**图标隐藏怎么自愈。** 隐藏前落一个标记文件。启动时发现标记残留，说明上次没恢复就退出了，先把桌面图标还回去再继续。

**只允许一个实例。** 用 `Local\DesktopFences.SingleInstance` 互斥体。重复启动把已有窗口叫到前台。

---

## 已知边界

| 边界 | 说明 |
|---|---|
| 仅 Windows x64 | 全程 Win32 API，没有跨平台实现 |
| 不追溯已有文件 | 监听只响应启动后的新事件 |
| 边缘 Dock / 热键 | 有开关与键位，界面效果与 `RegisterHotKey` 尚未实现 |
| 桌面路径 | 取自 `%USERPROFILE%\Desktop`，未走 `SHGetKnownFolderPath` |
| 无代码签名 | 首次运行可能被 SmartScreen 提示 |

## 许可

未指定。仅供学习与个人使用。
