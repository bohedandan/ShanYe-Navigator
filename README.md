# ShanYe Navigator

A community-made utility mod for **Over the Hill** (also written as **OverTheHill**), by **Danjuan Erwang (蛋卷儿王)**. ShanYe Navigator is known as **山野领航** in Chinese.

[简体中文说明](README.zh-CN.md) · [Feature guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/FEATURE-GUIDE.txt) · [Report a problem](SUPPORT.md)

## Download 3.2.0 Preview 1

[**Download the full Windows x64 package**](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/ShanYe-Navigator-3.2.0-Preview1-Offline-BepInEx-x64.zip) · [Release notes](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/RELEASE-NOTES.md) · [SHA-256 checksums](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/SHA256SUMS.txt) · [Older releases](https://github.com/bohedandan/ShanYe-Navigator/releases)

This preview supports **Over the Hill 26.12.22_4754739** (Steam build **27598189**) on Windows x64. Get the **Offline** ZIP above. GitHub’s automatic source archives do not include the installer. The full package includes BepInEx 6 IL2CPP x64 and offline Unity 6000.0.75 libraries. Use one loader at a time.

Prefer the previous menu on the same game build? [Download 3.1.1 RC3](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/ShanYe-Navigator-3.1.1-RC3-Offline-BepInEx-x64.zip). For Steam build **27479565**, use [3.1.1 RC2](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc2).

[RC3 release notes](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc3) · [RC3 feature guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/FEATURE-GUIDE.txt) · [RC3 history](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/RELEASE-HISTORY.txt)

## Find a control

Download [MENU-GUIDE.html](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/MENU-GUIDE.html) first, then open the saved file in your browser. You can search 218 menu entries and view 60 images rendered offline in two languages and two window sizes. The guide runs locally without launching the game. Images show sample data.

- With the menu open, press **Ctrl + F** or click the search box. Try **tires**, **fuel**, **轮胎** or a tuning ID such as `engine.torque`. Use the arrow keys and **Enter** to open the controls. You still choose whether to apply a change.
- Use **Go back** to return to the previous results. **Esc** closes search. If you already assigned Ctrl + F to another action, click the search box.
- Choose **Browse** and **Pin** to keep up to nine shortcuts on Home. **Recent** lists entries opened during the current session.
- On Home, choose **Garage**, **Explore**, **Convoy** or **Camp**. Camp groups weather, lights, trailers and tents.
- Select **Page help** and use **Open** on a linked topic to jump to its controls. The [bilingual guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/FEATURE-GUIDE.txt) contains 71 general topics and 131 tuning entries. The [release history](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/RELEASE-HISTORY.txt) is also available in Settings.

**Testing so far** covers 38 offline test groups, simulated fresh installation and upgrades from RC3. A local RC3 upgrade preserved the configuration files byte for byte. Both languages were checked in a simulated menu. This preview still needs in-game testing for rendering, input, driving and multiplayer.

## Install or update

1. Exit the game.
2. Extract the entire ZIP to a new folder. Do not run the manager from inside the archive.
3. Open **山野领航-安装更新卸载-ShanYe-Setup.exe** (the installer with the ShanYe icon). Keep the accompanying `程序文件` folder beside it. The installer needs that folder name.
4. Let the manager detect the game, or browse to the folder containing `over the hill.exe`.
5. Click **Install / Update** and wait for completion, then start the game through Steam.

The same button supports first installation and updates. Updating from the standard RC3 package keeps your language, bindings, HUD settings and appearance presets. You can leave your saves in place. If the installer reports an unsupported game build, stop and report the message.

The manager and in-game menu include English. Select **English / 中文** at the top of the menu. Internal package names and original legal notices are retained for compatibility and attribution.

## Main tools

The package retains Real Nights and Lights 1.4.0, Hydraulics 0.2.1 and OVH Render Optimizer 0.1.14.

- Searchable in-menu instructions for each feature page, in English and Chinese.
- Minimap, player markers, driving instruments, route traces, water warnings, estimated fuel use, FPS and latency display.
- Portable mechanic, saved-vehicle switching, tire fitting, owned accessories and installed community liveries.
- Experimental trailer and tent visuals.
- Side-specific accessories, layout editing, copies and saved presets.
- Transmission tuning, manual neutral and related vehicle options.
- Native-room team tools, gathering requests, gear approvals and accessory and paint sharing.
- Weather/time controls, accessory lighting, night settings, hydraulics and performance options.
- Configurable keyboard/controller bindings and saved preferences.

Availability depends on the current scene, ownership, host permissions and enabled settings. Multiplayer synchronization and late-join interactions still require cross-machine testing. Voice and text chat are not included. Scaling applies to accessories only.

## Default shortcuts

| Key | Action |
| --- | --- |
| Insert | Open or close the menu |
| End | Disable the mod |
| Ctrl + F | Search while the menu is open |
| Ctrl + F5 | Toggle the FPS optimizer |

Previously saved custom bindings take precedence. Other bindings can be reviewed in the display/settings section. Stop the vehicle before changing vehicles, accessories or tuning.

## Multiplayer

Create rooms through the game. To share layouts, tires, trailers or tents, the host and participating players should use the same **3.2.0 Preview 1** revision (`20261226-320-preview1`). With the menu open, check its bottom bar for gathering invitations and gear requests. Gear requests still require host approval. A guest can preview visuals alone. Only the host can approve changes to multiplayer tire grip and diameter. Room size follows the game. Trailers have no collision or towing load.

## Uninstall and save backup

Exit the game and choose **Uninstall** in the manager. You can install, update or uninstall without deleting saves. **Back up all slots** keeps only the latest backup. **Back up & delete all** affects **every local slot** of the selected account, up to five. Keep your own copy before replacing a backup. The game's active slot and account-wide Steam achievements have different scopes.

## Report a problem

See [SUPPORT.md](SUPPORT.md). For a missing translation, include a screenshot, language, menu path, game version and mod revision. Remove personal information first.

## Credits and license

- Menu, original features and integration by **Danjuan Erwang (蛋卷儿王)**.
- OVH Render Optimizer by **Putao Ban Dasuan (葡萄拌大蒜)**.
- Real Nights and Lights by **SquidFromWish**.
- Hydraulics by **Jonathon**.
- Earlier releases used OverTheHillUnlimited by **t04glovern / Nathan Glover**.
- ExtraGears reference/adaptation by **kaleLetendre**.
- BepInEx, MinHook and other dependencies retain their original authorship and licenses.

Original portions are distributed under the included **ShanYe Navigator Personal Use License 1.0**. This repository distributes binaries. The license does not grant open-source rights. Third-party licenses remain applicable. Full notices are included in the package. This is an unofficial mod and is not affiliated with the game developers or Steam.
