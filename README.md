# Eversoul Offline

**English** | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

Eversoul Offline runs the Eversoul game and its server together in one Android app (evo_s). This repository holds its public guide page.

- Guide page: <https://evo.everlib.pro>
- Installer: download the evo_s APK from the [latest release](https://github.com/GarnetRapture/EVO_SP/releases/latest). Apply for an account on the first launch; you can play once the operator approves you.
- **A data transfer issue requires a fresh install of evo_s.** In the previous app, open **GM → Server data management → Server backups**, pick an empty slot and tap **Save Here**. Check for a new `slot_*.db` file in `Download/EverSoul/DB`, then close the previous app.
- Keep `Download/EverSoul/server_id.txt` in place and install evo_s on the same device. If there are no saved accounts, evo_s automatically restores the latest full backup matching your existing server ID. Keep the previous app installed until you see your characters.
- **Game assets must be downloaded again.** For authenticated downloads with Hugging Face PRO, create `Download/EverSoul/Hf/hf_token.txt` before first launch. Save only your valid token starting with `hf_` on a single line. Keep it private.
- Page sections: Soul Diary, Game Wiki, Offline-only features (GM menu and schedules), News and Getting started sit on one page. The guide covers installation, first launch, backup and restore, files and slots, and troubleshooting in Korean, English, Japanese and Chinese.
- Page language: Korean, English, Japanese and Chinese (Simplified). Open a language directly with `?lang=ko`, `?lang=en`, `?lang=ja` or `?lang=zh-CN`.

## Play environments

evo_s runs on Android environments that support arm64-v8a.

| Environment | Installation |
| --- | --- |
| Windows · MuMuPlayer | Select the evo_s APK with the APK button. |
| Windows · LDPlayer | Drag the APK onto the window or press Ctrl + 3. |
| Windows · BlueStacks 5 | Drag the APK onto the window or use Install APK in the toolbar. |
| Linux · Waydroid | Install it with `waydroid app install` in a Wayland session. |
| Android phone · tablet | Open the APK in the Files app and install it. |

The APK cannot be installed on iOS. Export your DB from the GM menu before updating.

## Reporting a bug

1. Search the [existing issues](https://github.com/GarnetRapture/EVO_SP/issues) for the same problem first.
2. Open a [new issue](https://github.com/GarnetRapture/EVO_SP/issues/new/choose) and choose the bug report form in your language.
3. Fill in these 5 items.
   - The name of the installed game file and the date you installed it
   - The device you play on (MuMu, LDPlayer, phone and so on)
   - Your account UID and nickname
   - The screen where it happened, the button you pressed, the state just before, and the result you expected
   - The time the problem happened
4. Attach the log folder. Each launch creates a new folder with 2 log files under `Download/EverSoul/Logs` in device storage. Compress the folder of the launch where the problem happened into a zip file and drag it into the issue.
