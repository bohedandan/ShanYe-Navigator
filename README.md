# ShanYe Navigator

A community-made utility mod for **Over the Hill** (also written as **OverTheHill**), by **Danjuan Erwang (蛋卷儿王)**. ShanYe Navigator is known as **山野领航** in Chinese.

[简体中文说明](README.zh-CN.md) · [English and Chinese feature guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc2/FEATURE-GUIDE.txt) · [Report a problem](SUPPORT.md)

## Download 3.1.1 RC2

[**Download the full Windows x64 package**](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc2/ShanYe-Navigator-3.1.1-RC2-Offline-BepInEx-x64.zip) · [Release notes and SHA-256 checksums](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc2) · [Older releases](https://github.com/bohedandan/ShanYe-Navigator/releases)

This prerelease targets **Over the Hill 26.12.16_0e67476** (Steam build **27479565**). Pick the release that matches your game. The ZIP includes the bilingual installer, BepInEx 6 IL2CPP x64 and offline Unity 6000.0.75 libraries. Use one loader at a time.

## What's new

- The hydraulic gauge, shop descriptions, purchase and fitting buttons, and driving prompts follow the menu language. Enable hydraulics, then buy and install the upgrade at a mechanic.
- The controls and help pages share the same Chinese tuning labels. Nearby places and animals, mission types, key prompts, action results and common installation errors have Chinese descriptions.
- The winter build adds route traces, water warnings, a fuel estimate, tire fitting and experimental camping visuals. The game handles accessory stacking. ShanYe provides layout, scaling and presets.

**Validation** covers isolated builds, UI simulations, installer checks and simulated peer messages. In-game text rendering, driving and cross-PC multiplayer still need player feedback.

## Feature instructions

Every feature page has **How to use** at the top. Search in English or Chinese. Select a tuning item before opening help to focus on that entry. **Back to controls** or **Esc** returns to your previous position.

The [bilingual guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc2/FEATURE-GUIDE.txt) covers 71 general topics and 131 tuning entries. [Release history](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc2/RELEASE-HISTORY.txt) covers 34 revisions and is also available at the bottom of Settings.

## Install or update

1. Exit the game.
2. Extract the entire ZIP to a folder. Do not run the manager from inside the archive.
3. Open **山野领航-安装更新卸载-ShanYe-Setup.exe** (the installer with the ShanYe icon). Keep the accompanying `程序文件` folder beside it. The installer needs that folder name.
4. Let the manager detect the game, or browse to the folder containing `over the hill.exe`.
5. Click **Install / Update** and wait for completion, then start the game through Steam.

The same button supports first installation and updates. Existing language, key bindings, HUD preferences and appearance presets are retained. If the installer reports an unsupported game build, stop and report the message.

The manager and in-game menu include English. Select **English / 中文** at the top of the menu. Internal package names and original legal notices are retained for compatibility and attribution.

## Main tools

- Searchable in-menu instructions for each feature page, in English and Chinese.
- Minimap, player markers, driving instruments, FPS and latency display.
- Portable mechanic, saved-vehicle switching, owned accessories and installed community liveries.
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
| Ctrl + F5 | Toggle the FPS optimizer |

Previously saved custom bindings take precedence. Other bindings can be reviewed in the display/settings section. Stop the vehicle before changing vehicles, accessories or tuning.

## Multiplayer

Create rooms through the game. To share layouts, tires, trailers or tents, the host and participating players should use the same revision (`20261222-311-locale-rc2`). A guest can preview visuals alone. Only the host can approve changes to multiplayer tire grip and diameter. Room size follows the game. Trailers have no collision or towing load.

## Uninstall and save backup

Exit the game and choose **Uninstall** in the manager. You can install, update or uninstall without deleting saves. **Back up all slots** keeps only the latest backup. **Back up & delete all** affects **every local slot** of the selected account, up to five. Keep your own copy before replacing a backup. The game's active slot and account-wide Steam achievements have different scopes.

## Report a problem

See [SUPPORT.md](SUPPORT.md). For a missing translation, include a screenshot, language, menu path, game version and mod revision. Remove personal information first.

## Credits and license

- Menu, original features and integration: **Danjuan Erwang (蛋卷儿王)**.
- OVH Render Optimizer: **Putao Ban Dasuan (葡萄拌大蒜)**.
- Real Nights and Lights: **SquidFromWish**.
- Hydraulics: **Jonathon**.
- Earlier releases used OverTheHillUnlimited by **t04glovern / Nathan Glover**.
- ExtraGears reference/adaptation: **kaleLetendre**.
- BepInEx, MinHook and other dependencies retain their original authorship and licenses.

Original portions are distributed under the included **ShanYe Navigator Personal Use License 1.0**. This is a binary-distribution repository, not an open-source license grant. Third-party licenses remain applicable. Full notices are included in the package. This is an unofficial mod and is not affiliated with the game developers or Steam.
