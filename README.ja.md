# Eversoul Offline

[English](README.md) | [한국어](README.ko.md) | **日本語** | [简体中文](README.zh-CN.md)

Eversoul Offlineは、エバーソウルのゲームとサーバーをひとつのAndroidアプリ（evo_s）で動かします。このリポジトリには公開案内ページを置いています。

- 案内ページ：<https://evo.everlib.pro>
- インストールファイル：[最新リリース](https://github.com/GarnetRapture/EVO_SP/releases/latest)からevo_s APKをダウンロードします。初回起動時に登録を申請し、運営者が承認するとプレイできます。
- **以前利用していた方は、必ず先にevo_fixを実行してから新しいevo_sを起動してください。** 同じリリースにあるevo_fixが、既存のDBを先にバックアップし、アセットを移して、エラーを修正します。Android 13以降が必要です。
- ページの構成：精霊日誌、ゲームWiki、オフライン専用機能（GMメニューと日程）、お知らせ、はじめにを1ページにまとめています。プレイ案内では、インストール、初回起動、バックアップと復元、ファイルとスロット、トラブル対応を韓国語・英語・日本語・中国語で案内します。
- ページの言語：韓国語・英語・日本語・中国語（簡体字）に対応しています。アドレスに `?lang=ko`、`?lang=en`、`?lang=ja`、`?lang=zh-CN` を付けると、その言語で開きます。

## プレイ環境

arm64-v8aに対応したAndroid環境で動作します。

| 環境 | インストール |
| --- | --- |
| Windows · MuMuPlayer | APKボタンからevo_s APKを選びます。 |
| Windows · LDPlayer | ウィンドウにAPKをドラッグするか、Ctrl + 3でインストールします。 |
| Windows · BlueStacks 5 | ウィンドウにAPKをドラッグするか、ツールバーのAPKインストールを使います。 |
| Linux · Waydroid | Waylandセッションで `waydroid app install` を使ってインストールします。 |
| Androidスマホ・タブレット | ファイルアプリでAPKを開いてインストールします。 |

iOSにはこのAPKをインストールできません。更新する前に、GMメニューでDBを書き出しておいてください。

## 不具合の報告

1. まず[既存のIssue](https://github.com/GarnetRapture/EVO_SP/issues)に同じ問題がないか探してください。
2. [新しいIssue](https://github.com/GarnetRapture/EVO_SP/issues/new/choose)を開き、日本語の不具合報告フォームを選んでください。
3. 次の5項目を書いてください。
   - インストールしたゲームファイルの名前とインストールした日付
   - プレイしている端末（MuMu、LDPlayer、スマホなど）
   - アカウントのUIDとニックネーム
   - 問題が起きた画面、押したボタン、直前の状態、期待した結果
   - 問題が起きた時刻
4. ログのフォルダを添付してください。起動するたびに、端末ストレージの `Download/EverSoul/Logs` に新しいフォルダが作られ、ログファイルが2個残ります。問題が起きたときのフォルダをzipファイルに圧縮し、Issueにドラッグしてください。