# 山野领航 · 越过山丘

[English](README.md) · [下载 3.1.1 RC3 完整包](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/ShanYe-Navigator-3.1.1-RC3-Offline-BepInEx-x64.zip) · [更新说明和文件校验](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc3) · [历史版本](https://github.com/bohedandan/ShanYe-Navigator/releases)

山野领航是蛋卷儿王制作的《越过山丘》非官方辅助 MOD。本次预发布版仅适用于 **Windows 64 位，Steam 构建 27598189（26.12.22_4754739）**。已包含 BepInEx 6 IL2CPP x64 和 Unity 6000.0.75 离线库。不要混装两个加载器。

如果游戏还是 **27479565**，请用 [3.1.1 RC2](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc2)。如果游戏已更新到 **27598189**，旧安装器会提示版本不匹配。请下载上方的 RC3 完整包，按下面的步骤更新。

## 怎样安装和切换中文

1. 退出游戏。下载上面的完整包，解压到一个新文件夹。GitHub 自动生成的 Source code 里没有安装器。
2. 双击 **山野领航-安装更新卸载-ShanYe-Setup.exe**。旁边的 **程序文件** 文件夹请一起保留。
3. 核对目录里有 `over the hill.exe`，点击 **安装 / 更新**。如果提示游戏版本不匹配，请先停下，核对构建号。
4. 从 Steam 启动游戏。默认按 **Insert** 开菜单。第一次选 **中文（简体）**，点 **Continue / 确认进入**。已经选过英文的，点菜单右上角 **English / 中文** 就能切换。
5. 每页上方可查使用简介。更新记录在 **显示与设置** 最下方。

老用户可以直接更新，保留原来的语言、按键、显示和外观方案。默认 **End** 停用辅助，**Ctrl + F5** 切换帧率优化。改过键的以自己的设置为准。

## RC3 更新了什么

- 跟进 12 月 22 日的游戏热修复，更新了安装器和辅助的版本识别。
- 银峰、福特山、湖景等 7 个地点更换了编号，附近查询已同步更新中英文名称。
- 继续使用已汉化的灯光组件 Real Nights and Lights 1.4.0，保留液压悬挂 0.2.1 和画面优化器 0.1.14。三项都已整合，无需单独安装。
- 液压仪表、机械师商店和操作提示会跟随菜单语言。启用液压悬挂后，记得去机械师处购买并安装。

[全部功能简介](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/FEATURE-GUIDE.txt) 共 202 条，其中含 131 条调校说明。[历史更新记录](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/RELEASE-HISTORY.txt) 共 35 条，早期记录里有些功能已经下线。

## 冬季整合功能

首页能开关行驶轨迹、涉水提醒和燃油估算。涉水提醒反映车辆当前位置，油耗只作估算。随身机械师可以换车、装配件、试轮胎和防滑链。原版负责同侧多件装饰，山野领航保留布局、缩放和方案。

拖车和远征帐篷属于实验功能。先在车库装好远征帐篷，再停车展开。拖车暂时没有碰撞和牵引负载。

联机沿用游戏原版人数。客机单独安装可预览本机外观。要互相看见布局、轮胎、拖车和帐篷，请房主和参与的队友统一使用 **3.1.1 RC3**（`20261222-311-hotfix-rc3`）。联机抓地和轮径需要房主确认。

## 存档和卸载

退出游戏后，用安装器的 **完整卸载** 移除辅助。安装、更新、卸载都不用删档。

安装器的整账号备份只保留最近一份。**备份并删除全部** 会清空所选账号目录下的全部本地存档，最多五个槽位。只想删一个槽位时不要用它。单人解锁操作针对当前存档，Steam 成就由同一账号下的存档共用。

## 反馈与署名

已完成 36 组离线检查和 13 个安装场景的验证，包括从 RC2 升级和识别不匹配的游戏版本。本机已进入翡翠湖单人地图。运行记录显示仪表读到了发动机转速，小地图和配件灯光已启用。跨电脑联机和长途驾驶仍待验证。遇到漏译、乱码或文字被遮挡，请在 [Issues](https://github.com/bohedandan/ShanYe-Navigator/issues) 留下截图、功能路径、游戏版本和辅助版本。发图前遮住账号、房间码和本机路径。

[作者与组件署名](README.md#credits-and-license) · [个人使用许可](LICENSE.txt)。第三方组件保留各自的许可，完整说明随安装包提供。
