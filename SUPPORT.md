# Bug reports

If you see a build mismatch, check the game build first. [RC3](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc3) supports Steam build **27598189**. [RC2](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc2) supports **27479565**. Extract the matching ZIP into a new folder. If the error persists, include the exact message in your report.

Please include the following details in your GitHub issue.

- ShanYe Navigator version, candidate revision/package filename and game build.
- Single player, multiplayer host or client, and player count.
- What you did, what happened and what you expected.
- Other installed mods and any screenshot or exact error.

For a crash or loading issue, attach BepInEx/LogOutput.log from the game folder after reviewing it for private names and local paths. Do not post passwords, access tokens or personal save data.

3.1.1 RC3 uses the game's native rooms. For team tools or synchronization issues, include the host's and affected player's helper versions, who joined later, and what each player saw. If reporting a save-folder detection problem, mention whether the game's save migration finished and how many locations the installer listed. Redact account IDs and personal paths from screenshots.

For help-panel layout problems, include the menu language, resolution, menu scale and screenshot. If an unavailable entry is marked in the guide, that label does not mean the feature was enabled or tested.

For release-history or language-dialog input problems, also say which native game screen was behind the menu and whether you were using a keyboard/mouse or controller.

## 中文反馈

提示游戏版本不匹配时，请先核对构建号。Steam 构建 **27598189** 对应 **RC3**，**27479565** 对应 **RC2**。将对应的完整包解压到新文件夹后再试。仍有报错时，请附上完整提示。

欢迎直接用中文提交问题。请写上游戏构建号、山野领航版本、单人或主客机身份，以及出现问题前的操作。反馈漏译或乱码时，请附菜单路径、界面语言、分辨率、菜单缩放和截图。液压悬挂的问题请说明发生在机械师商店、驾驶仪表还是操作提示。

如需提供日志，先检查 `BepInEx/LogOutput.log`，遮住账号、房间码、昵称和个人路径。请勿上传存档、密码或令牌。
