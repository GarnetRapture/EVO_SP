# Eversoul Offline

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | **简体中文**

Eversoul Offline 将永恒灵魂的游戏与服务器放在同一个 Android 应用（evo_s）中运行。本仓库存放公开说明页面。

- 说明页面：<https://evo.everlib.pro>
- 安装文件：请从[最新发布](https://github.com/GarnetRapture/EVO_SP/releases/latest)下载 evo_s APK。首次启动时提交注册申请，管理员批准后即可游玩。
- **由于数据迁移问题，需要全新安装 evo_s。** 在旧应用中打开 **GM → 服务器数据管理 → 整个服务器备份**，选择空槽位并点击「保存到此槽」。确认 `Download/EverSoul/DB` 中已生成新的 `slot_*.db` 文件，再退出旧应用。
- 保留 `Download/EverSoul/server_id.txt`，在同一设备上全新安装 evo_s。若没有已保存的账号，应用会自动恢复与原服务器 ID 匹配的最新完整备份。确认角色已恢复之前，请勿卸载旧应用。
- **游戏资源需要重新下载。** Hugging Face PRO 用户可在首次启动前创建 `Download/EverSoul/Hf/hf_token.txt` 文件，仅用一行写入本人以 `hf_` 开头的有效令牌，保存后即可通过账号认证下载。请勿分享令牌。
- 页面内容：精灵日志、游戏百科、离线专属功能（GM 菜单与日程）、服务动态、新手指引都在同一个页面中。游玩指南用韩语、英语、日语和中文说明安装、首次启动、备份与还原、文件与槽位以及故障排除。
- 页面语言：支持韩语、英语、日语和中文（简体）。在地址后加上 `?lang=ko`、`?lang=en`、`?lang=ja` 或 `?lang=zh-CN` 即可直接以该语言打开。

## 游玩环境

可在支持 arm64-v8a 的 Android 环境中运行。

| 环境 | 安装方法 |
| --- | --- |
| Windows · MuMuPlayer | 通过 APK 按钮选择 evo_s APK。 |
| Windows · LDPlayer | 将 APK 拖到窗口中，或按 Ctrl + 3 安装。 |
| Windows · BlueStacks 5 | 将 APK 拖到窗口中，或使用工具栏中的安装 APK。 |
| Linux · Waydroid | 在 Wayland 会话中使用 `waydroid app install` 安装。 |
| Android 手机 · 平板 | 在文件应用中打开 APK 并安装。 |

此 APK 无法安装在 iOS 上。更新前请先在 GM 菜单中导出 DB。

## 反馈错误

1. 先在[已有的 Issue](https://github.com/GarnetRapture/EVO_SP/issues)中查找是否有相同的问题。
2. 打开[新的 Issue](https://github.com/GarnetRapture/EVO_SP/issues/new/choose)，选择简体中文的错误反馈表单。
3. 填写以下 5 项内容。
   - 所安装游戏文件的名称和安装日期
   - 游玩所用的设备（MuMu、LDPlayer、手机等）
   - 账号的 UID 和昵称
   - 出现问题的画面、按下的按钮、问题出现前的状态以及期望的结果
   - 出现问题的时间
4. 附上日志文件夹。每次启动游戏时，设备存储的 `Download/EverSoul/Logs` 中会新建一个文件夹并留下 2 个日志文件。请将出现问题时的文件夹压缩为 zip 文件，拖到 Issue 中。
