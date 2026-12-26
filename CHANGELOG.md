# ShanYe Navigator 3.2.0 Preview 1

[Windows x64 preview](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/ShanYe-Navigator-3.2.0-Preview1-Offline-BepInEx-x64.zip) for **Over the Hill 26.12.22_4754739**, Steam build **27598189**. Revision `20261226-320-preview1`. [中文说明](README.zh-CN.md) · [Release notes](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/RELEASE-NOTES.md) · [Checksums](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/SHA256SUMS.txt)

- Search from any page by English or Chinese name, alias or tuning ID. Use the arrow keys and Enter to open controls. Returning restores the previous search, filters and scroll position. Existing shortcut bindings take priority over Ctrl + F.
- Pin up to nine shortcuts on Home. Recent entries stay in memory for the session. Garage, Explore, Convoy and Camp bring related controls together.
- Open linked controls from Page help. Gathering invitations and gear requests now appear at the bottom of the open menu. The mod checks that a queued reply still matches a valid invitation.
- Room size follows the game. Use this same revision on the host and all participating clients. [3.1.1 RC3](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc3) remains available for the same Steam build.

Download [MENU-GUIDE.html](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/MENU-GUIDE.html) and open the saved file in a browser. Explore 218 menu entries and 60 offline images without starting the game. The [bilingual guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/FEATURE-GUIDE.txt) has 202 help entries. The [release history](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.2.0-preview1/RELEASE-HISTORY.txt) covers 36 revisions.

Offline checks covered 38 test groups, a simulated fresh install and a simulated RC3 upgrade. One actual RC3 upgrade also preserved all 34 configuration files. Both menu languages were tested in a stand-in renderer. In-game input, rendering, driving and live multiplayer remain untested for Preview 1.

# ShanYe Navigator 3.1.1 RC3

Windows x64 prerelease for **Over the Hill 26.12.22_4754739**, Steam build **27598189** only. Revision `20261222-311-hotfix-rc3`. [中文说明](README.zh-CN.md)

- Updated the mod and installer for the December 22 hotfix. Players on Steam build 27479565 should continue using [RC2](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.1.1-rc2).
- Updated seven location IDs in the English and Chinese nearby search results, including Silver Peak, Ford Mountain and Lake View.
- Retained the localized Real Nights and Lights 1.4.0, Hydraulics 0.2.1 and OVH Render Optimizer 0.1.14. The [bilingual guide](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/FEATURE-GUIDE.txt) has 202 entries. The [release history](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc3/RELEASE-HISTORY.txt) covers 35 revisions.
- Use the same RC3 package on the host and participating clients. Room capacity follows the game.

Offline validation covered 36 test groups and 13 installer scenarios, including upgrading from RC2, rejecting a mismatched build and preserving settings. A Steam single-player test reached Emerald Lake. Runtime logs showed an engine RPM reading, with the minimap and accessory lighting active. Long drives and cross-PC multiplayer remain untested.

# ShanYe Navigator 3.1.1 RC2

Windows x64 prerelease for **Over the Hill 26.12.16_0e67476**, Steam build **27479565**. Revision `20261222-311-locale-rc2`. [中文说明](README.zh-CN.md)

- Localized the hydraulic gauge, mechanic shop and prompts in the integrated component. Updated Chinese tuning controls, action results, nearby places and animals, missions, keyboard and controller prompts, and installer diagnostics.
- Unified the names used in controls and 202 bilingual help entries. The in-menu history now includes 34 revisions. Preserved stored key codes, presets and the English language option.
- This package also includes the winter changes since the previous GitHub release. The game handles stacked decorations. ShanYe adds side-aware layouts, route traces, water warnings, a fuel estimate, tire fitting, and experimental trailer and tent visuals.
- Use RC2 on the host and participating clients for shared features. The host controls tire physics. Save backup and deletion in the manager cover all local slots under the selected account.

Offline validation covered 36 test groups and 11 synthetic installation scenarios, including upgrades from 3.1.0 and 3.1.1 RC1. Actual in-game rendering and multiplayer remain unverified. [Full bilingual history](https://github.com/bohedandan/ShanYe-Navigator/releases/download/v3.1.1-rc2/RELEASE-HISTORY.txt)

# ShanYe Navigator 3.0.9 RC1

Windows x64 prerelease for Over the Hill **26.11.19_CB94FA2** (Steam build **26790649**). Revision `20261126-rc1-native-rooms`.

- Removed room expansion and its menu shortcuts. The game now controls capacity. Team gathering, gear approvals and appearance sharing still use the existing team channel.
- Updated inventory, currency and saving for the current game profile. Backups use the active account after the game's save migration. The installer can select from legacy and Steam account save folders.
- Fixed a hydraulics compatibility issue caused by a change to where the game stores the profile name.

A real upgrade from 3.0.8 RC2 reached Emerald Lake in single player. The vehicle, minimap and dashboard loaded. Both menu paths were checked for removal of expansion. All 10 files in the backup made by the game's migration matched the pre-launch copies. Extended driving, in-game hydraulics, manual backup and cross-machine multiplayer remain unverified in this revision. [Downloads and installation](https://github.com/bohedandan/ShanYe-Navigator/releases/tag/v3.0.9-rc1)

# ShanYe Navigator 3.0.8 RC2

For Over the Hill **26.11.06_db90b37 / Steam build 26489201**, Windows x64, BepInEx only.
Revision **20261114-rc2-menu-input**. This is a prerelease.

## Changes

- Updated room-creation hooks for the new game network library. Kept the official networking library and the existing 8/16-player options. Ordinary four-player mode remains available.
- Added 29 searchable release-history entries in English and Chinese. Open Display & Settings > Display & Keys and scroll to the bottom.
- Added a recognizable bilingual installer filename and ShanYe icon. Main buttons show Chinese and English.
- Fixed the missing tuning-preset name/path inputs. Invalid files are rejected before saving. Importing does not apply settings to the vehicle.
- Added native UI pointer isolation while the mod menu is open after finding that language-dialog clicks could also select a map in the background.
- Kept the matching offline Unity library cache, saved preferences and existing accessory presets.

## Install or update

Exit the game, extract the complete ZIP and run **山野领航-安装更新卸载-ShanYe-Setup.exe**. Keep the adjacent **程序文件** folder. Detect/browse to the folder containing `over the hill.exe`, choose **Install / Update**, and start through Steam. Existing users should update directly. Do not uninstall first.

By default, use **Insert** for the menu, **End** to disable the mod, **Ctrl+F5** for the FPS optimizer. Saved bindings take precedence. Select **English / 中文** at the top of the menu. Do not use **Back up & delete** for an ordinary update. That option clears game progress.

## Validation and limits

The current revision passed local English/Chinese release-history display, version search/clear, same-language return position, language-dialog click-through and native-button recovery checks. The installer icon, bilingual labels, automatic path detection and running-game preview refusal were observed. The original Chinese language preference was restored. This is one-machine UI validation, not multiplayer acceptance.

Local x64 build, native reference/target checks, production-code input/help fixtures, archive integrity and isolated installation/upgrade checks passed. Test doubles and synthetic directories do not establish multiplayer behavior. Real 4/8/16-player sessions, late joining, reconnection, cross-machine appearance/gathering/gear synchronization, and extended driving remain unverified in this task. No real multiplayer participant count was accepted.

All players in an expanded room should use this package. The host selects capacity outside a room, then creates a new room. A client's setting cannot expand the host's room.

Voice, text chat and whole-vehicle scaling remain removed. Accessory position, rotation and scaling remain available. Older releases are preserved for their supported game builds.

## Credits and feedback

Menu and integration by **Danjuan Erwang (蛋卷儿王)**. FPS optimizer by **Putao Ban Dasuan (葡萄拌大蒜)**. Real Nights and Lights by **SquidFromWish**. Hydraulics by **Jonathon**. OverTheHillUnlimited by **t04glovern / Nathan Glover**. ExtraGears reference/adaptation by **kaleLetendre**. Original licences and further notices are included. This project distributes binaries without granting an open-source licence.

Report bugs in this repository's Issues with the game/mod version, role, player count, steps and screenshot. For crashes, attach `BepInEx/LogOutput.log` after checking it for private names and local paths. Do not upload credentials or personal saves.


---

# In-menu help candidate - November 10, 2026

ShanYe Navigator 3.0.7 RC4 - In-menu help update
November 10, 2026 | Candidate revision 20261110-rc4-help1

Added How to use on all 11 feature pages. Read the current page or search all help entries in English or Chinese. Selecting a tuning item first focuses its instructions. Use Back to controls or Esc to return without changing the previous page's scroll position.

The guide contains 60 topic summaries and 142 tuning-catalogue entries. It explains the steps, parking requirements, host/client permissions and saved-progress effects. Unavailable entries are explicitly marked. These are 202 help entries, not 202 independently validated features.

Existing RC4 users must run Install / Update to receive the help update. The offline Unity cache and installer remain included and unchanged. This update does not change gameplay, multiplayer protocol, configuration format or dependencies.

Builds and 791 game/Unity references passed, alongside isolated help checks, menu geometry, archive integrity and synthetic install/update/uninstall checks. Installed on the project owner's machine with existing settings and save-file hashes preserved. Actual in-game help rendering/input and full 16-player acceptance remain pending.

Tuning-preset import currently lacks a file-path input. The guide documents this limitation. Existing save/load/export actions are separate.

BepInEx x64 for game build 26.10.30_426818b / Steam build 26326013.
Voice, text chat and whole-vehicle scaling remain removed. Accessory scaling is retained.


---

RC4 offline-library packaging update - 2026-11-09

The installer validates versioned dependencies using package metadata. Checks cover the Unity engine version, required archive modules, loader/runtime/plugin presence and hashes, and loader cache/source compatibility. Custom cache/source configurations are reported before any changes, rather than overwritten. The manager no longer treats a matching main DLL as proof that dependencies are healthy.

This complete installer includes the Unity 6000.0.75 base-library archive. Install / Update copies it to BepInEx/unity-libs/6000.0.75.zip and repairs missing or damaged copies. With the normal BepInEx cache/source configuration, the loader uses this file instead of downloading it on first startup.

Exit the game, fully extract this package and run ShanYe-Manager.exe -> Install / Update, even if RC4 is already installed. No separate repair package is needed. Keep the inner Unity ZIP intact. Interface generation still runs and can take time.

Mod/loader binaries, game fingerprint checks, saved settings and multiplayer protocol are unchanged. Custom loader cache/source paths may need separate review. This removes one Unity-library download dependency. Steam/multiplayer and unrelated services still require their usual connectivity.

The libraries come from the known working local BepInEx cache. ZIP integrity and all 73 extracted DLLs were checked. The matching loader's cached-library method passed isolated checks. Startup on the affected player's machine and full 16-player multiplayer acceptance remain pending.

Original endpoint https://unity.bepinex.dev/libraries/6000.0.75.zip
Archive SHA256 53C15D574B129486F71F93825677983787E7242AED98D083D3DB93B87A985655
Unity/BepInEx materials retain their respective rights and terms. Existing package licenses/notices remain applicable.


# ShanYe Navigator 3.0.7 RC4

This update focuses on loading and expanded-session stability.

- Fixed the single-player initialization path being expanded from one slot to sixteen. The project owner confirmed that entering the single-player map works after this fix.
- Replaced the rejected 37-entry expanded player dictionary with the original 17-entry layout and restored 16 internal player slots.
- Limited expanded-session settings to 8 or 16 players. All peers must update and the host must create a new room.
- Removed convoy voice in this release line while retaining shared control messaging and existing settings.
- Included the installation/update manager, English instructions, credits and original licenses.

## Validation

Managed builds, reference checks, 314 local capacity/layout fixture checks, archive integrity and isolated installation/update/uninstall checks passed. The RC4 package was installed on the project owner's machine and single-player loading was confirmed working.

**Pending real-player validation** includes full 16-player sessions, cross-machine synchronization, late-join interactions and long multiplayer sessions. Local fixtures do not replace real-player testing.

Replace the RC1/RC2/RC3 test packages with this RC4 build. This is a prerelease, not a fully accepted stable release.

## Install

Exit the game, extract the complete ZIP, open ShanYe-Manager.exe, select/detect the game folder, choose Install / Update and start the game through Steam. Keep the accompanying program folder beside the manager. See README.txt in the ZIP for details.

Game build 26.10.30_426818b / Steam 26326013. BepInEx x64 revision 20261108-rc4-singleplayer.
