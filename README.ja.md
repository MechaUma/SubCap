# SubCap

**訳文を読みながら、プレイへの没入を切らさない。**

SubCap は、ゲーム画面の近くに訳文を HUD 型字幕として表示するデスクトップ字幕ツールです。読み取りたい範囲を選ぶと、プレイ画面の上部付近に訳文が表示され、視線を大きく外さずにゲーム内テキストを追えるようになります。

[最新版をダウンロード](https://github.com/MechaUma/SubCap/releases/latest)

[English README](README.md)

![ゲーム画面の近くに SubCap の HUD 型字幕を表示した例](assets/hero/subcap-hero-overlay-ja.png)

## 主な特徴

- 🎮 ゲーム画面の近くに訳文を表示する HUD 型字幕
- 🔒 外部翻訳 API キー不要のローカル実行
- ⚡ 少ない設定ですぐ使えるシンプルな導線
- 🧩 必要なモデルは初回起動時に自動取得
- 🔎 原文と訳文を並べて確認できる調査モード

## こんな用途に向いています

- 日本語未対応ゲームをプレイしたい
- 画面上の外国語テキストをプレイしながら理解したい
- 画面を切り替えず翻訳を確認したい
- アイテム説明、メニュー、短い説明文をその場で確認したい
- 気になる表現の原文と訳文を並べて確認したい

## はじめ方

1. [最新版](https://github.com/MechaUma/SubCap/releases/latest) を開きます。
2. 通常は installer をダウンロードします。手動で配置したい場合だけ portable package を使います。
3. SubCap を起動します。
4. 案内に従って必要な OCR / 翻訳モデルをダウンロードします。
5. 読み取りたい画面範囲を選びます。範囲設定後、字幕は自動で開始します。

## プレビュー

![ゲーム内テキストの変化に合わせて SubCap の字幕が更新される例](assets/screenshots/subcap-live-update-ja.gif)

SubCap は、読み取ったゲーム内テキストの変化に合わせて字幕を更新します。文章が変わるたびに範囲を選び直す必要はありません。

![SubCap の調査モードで原文と訳文を並べて確認する例](assets/screenshots/subcap-investigation-mode.png)

調査モードでは、気になる表現の原文と訳文を並べて確認できます。

## FAQ / 補足

### 対応 OS は何ですか？

現在対応している OS は Windows です。

### モデルは installer に含まれますか？

含まれません。必要な OCR / 翻訳モデルは、インストール後にダウンロードします。これによりアプリ本体のサイズを抑え、モデル更新にも柔軟に対応できます。

### どのファイルをダウンロードすればよいですか？

通常利用では installer を選んでください。portable package は、次のような場合に使います。

- 手動で配置したい
- インストールせずに動作確認したい
- 更新時にアプリフォルダを自分で差し替えたい

### 外部翻訳 API キーは必要ですか？

ローカル完結の構成では必要ありません。

### .NET は手動でインストールする必要がありますか？

installer では必要な .NET Runtime の導入も行います。portable package で Windows から案内が出た場合は、.NET Runtime を手動でインストールしてください。

- 公式ダウンロード: [.NET 10.0 をダウンロード](https://dotnet.microsoft.com/download/dotnet/10.0)
- winget: `winget install Microsoft.DotNet.Runtime.10`
