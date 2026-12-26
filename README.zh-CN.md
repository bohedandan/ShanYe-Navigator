# 山野领航 · 越过山丘

[English](README.md) · [下载 3.2.0 Preview 1 完整包](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/ShanYe-Navigator-3.2.0-Preview1-Offline-BepInEx-x64.zip) · [更新说明](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/RELEASE-NOTES.md) · [SHA-256 校验](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/SHA256SUMS.txt) · [历史版本](https://github.com/bohedandan/ShanYe-Navigator/releases)

山野领航是蛋卷儿王制作的《越过山丘》非官方辅助 MOD。本次预览版仅适用于 **Windows 64 位，Steam 构建 27598189（26.12.22_4754739）**。已包含 BepInEx 6 IL2CPP x64 和 Unity 6000.0.75 离线库。请勿混装其他加载器。

同一游戏版本想继续用旧菜单，可以下载 [3.1.1 RC3 完整包](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/ShanYe-Navigator-3.1.1-RC3-Offline-BepInEx-x64.zip)。如果游戏构建号还是 **27479565**，请用 [3.1.1 RC2](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc2)。

[RC3 发布页](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc3) · [RC3 功能说明](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/FEATURE-GUIDE.txt) · [RC3 更新记录](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/RELEASE-HISTORY.txt)

## 新菜单怎么找功能

想先看界面，可以下载 [MENU-GUIDE.html](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/MENU-GUIDE.html)，保存到电脑后用浏览器打开。里面可以查 218 个菜单入口，也能切换中英文和两种窗口大小，查看共 60 张离线预览图。页面不会启动游戏，图片里用的是模拟数据。

- 打开菜单，按 **Ctrl + F** 或点顶部搜索框。试试“轮胎”“油耗”“四挡”，也可以输入英文名或调校编号。上下键选择，回车打开设置。搜到轮胎后，还得自己点应用才会换胎。
- 点 **返回上一页** 可以接着看刚才的结果，按 **Esc** 退出搜索。改过 Ctrl + F 的玩家直接点搜索框，原按键优先。
- 在 **功能目录** 里点 **收藏**，旅途主页最多能固定 9 项。**最近打开** 只记本次游戏里打开过的入口。
- 主页可以按车辆改装、探索越野、结伴出发和夜间露营找功能。打算露营时，天气、灯光、拖车和帐篷就在一起。
- 点页面上方的 **使用简介**，带 **前往功能** 按钮的说明可以直接跳到对应设置。[中英文功能简介](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/FEATURE-GUIDE.txt) 收录 71 个通用主题和 131 项调校说明。[历史更新记录](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/RELEASE-HISTORY.txt) 也可以在显示与设置里查看。

## 怎样安装和切换中文

1. 退出游戏。下载上面的完整包，解压到一个新文件夹。GitHub 自动生成的 Source code 里没有安装器。
2. 双击 **山野领航-安装更新卸载-ShanYe-Setup.exe**。旁边的 **程序文件** 文件夹请一起保留。
3. 核对目录里有 `over the hill.exe`，点击 **安装 / 更新**。如果提示游戏版本不匹配，请先停下，核对构建号。
4. 从 Steam 启动游戏。默认按 **Insert** 开菜单。第一次选 **中文（简体）**，点 **Continue / 确认进入**。已经选过英文的，点菜单右上角 **English / 中文** 就能切换。
5. 每页上方可查使用简介。更新记录在 **显示与设置** 最下方。

普通版 RC3 用户可以直接更新，保留原来的语言、按键、显示和外观方案。默认 **End** 停用辅助，**Ctrl + F5** 切换帧率优化。改过键的以自己的设置为准。

## 车辆与联机

已整合灯光组件 Real Nights and Lights 1.4.0、液压悬挂 0.2.1 和画面优化器 0.1.14，无需单独安装。液压仪表、机械师商店和操作提示会跟随菜单语言。启用液压悬挂后，记得去机械师处购买并安装。

首页能开关行驶轨迹、涉水提醒和燃油估算。涉水提醒反映车辆当前位置，油耗只作估算。随身机械师可以换车、装配件、试轮胎和防滑链。原版负责同侧多件装饰，山野领航保留布局、缩放和方案。

拖车和远征帐篷属于实验功能。先在车库装好远征帐篷，再停车展开。拖车暂时没有碰撞和牵引负载。

联机沿用游戏原版人数。客机单独安装可预览本机外观。要互相看见布局、轮胎、拖车和帐篷，请房主和参与的队友统一使用 **3.2.0 Preview 1**（`20261226-320-preview1`）。打开菜单后，集合邀请和挡位申请会显示在底栏。挡位申请、联机抓地和轮径仍需房主确认。

## 存档和卸载

退出游戏后，用安装器的 **完整卸载** 移除辅助。安装、更新、卸载都不用删档。

安装器的整账号备份只保留最近一份。**备份并删除全部** 会清空所选账号目录下的全部本地存档，最多五个槽位。只想删一个槽位时不要用它。单人解锁操作针对当前存档，Steam 成就由同一账号下的存档共用。

## 反馈与署名

本次预览版已通过 38 组离线检查，并在临时目录模拟了首次安装和 RC3 升级。在一台安装 RC3 的电脑上实际升级后，34 个配置文件的内容保持不变。中英文菜单已做模拟点测，游戏内显示、输入法、驾驶和真人联机尚未实测。遇到漏译、乱码或文字被遮挡，请在 [Issues](https://github.com/bohedandan/ShanYe-Navigator/issues) 留下截图、功能路径、游戏版本和辅助版本。发图前遮住账号、房间码和本机路径。

[作者与组件署名](README.md#credits-and-license) · [个人使用许可](LICENSE.txt)。第三方组件保留各自的许可，完整说明随安装包提供。
