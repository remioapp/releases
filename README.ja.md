<p align="center">
  <img src=".github/media/icon.webp" width="112" height="112" alt="Remio">
</p>

<h1 align="center">Remio</h1>

<p align="center"><b>どの画面からでも、MacやPCを操作できます。</b></p>

<p align="center">Remioは無料で使えるリモートデスクトップアプリです。iPhone、iPad、Androidのスマートフォンやタブレット、パソコン、Apple TV、Android TV、Apple Vision Proから、自宅でもインターネット越しでも、Mac、Windows、Linuxのコンピューターを操作できます。このリポジトリでは公式インストーラーを配布しています。</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>日本語</b> · <a href="README.ko.md">한국어</a></p>

<p align="center">
  <a href="https://apps.apple.com/app/remio-remote-desktop/id6759306575"><img src="https://img.shields.io/badge/App_Store-iPhone_·_iPad_·_Mac_·_TV_·_Vision_Pro-0D96F6?style=for-the-badge&logo=appstore&logoColor=white" alt="App Storeからダウンロード"></a>
  <a href="https://play.google.com/store/apps/details?id=com.remio.client"><img src="https://img.shields.io/badge/Google_Play-Android_·_Android_TV-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Playで手に入れよう"></a>
  <a href="https://remio.net/ja/download?ct=gh-readme-ja"><img src="https://img.shields.io/badge/Remio_Host-Mac_·_Windows_·_Linux-6C5CE7?style=for-the-badge" alt="Remio Hostをダウンロード"></a>
</p>

## できること

- **コンピューターを遠隔操作**：スマートフォンやタブレットから、Mac、Windows、Linuxを操作。タッチ、トラックパッドモード、キーボード、マウス、コントローラーに対応します。
- **複数のコンピューターを1つの画面に**：Remio Workspaceで複数のコンピューターを並べて開き、同時に最大4画面を表示できます。
- **セカンドディスプレイ（サブディスプレイ）**：iPhone、iPad、Android端末、別のパソコンやテレビを、コンピューターの拡張画面にできます。自宅でも外出先でも、2台を直接接続できれば使えます。1台目のセカンドディスプレイは無料です。
- **ファイルとクリップボード**：一方の端末でコピーして、もう一方で貼り付け。写真やファイルはコンピューターの画面にドロップできます（直接接続なら無料、中継サーバー経由はRemio Proが必要）。
- **ゲーム**：コントローラーは最大4台。WindowsとLinuxでは本物のXbox 360またはDualShock 4として、MacではDualShock 4として認識されます。

## 必要な環境

| 操作されるコンピューター（Remio Hostを入れる） | 操作する端末（Remioを入れる） |
|---|---|
| macOS 15以降（Appleシリコン） | iPhone / iPad：iOS / iPadOS 18以降 |
| Windows 10（1809）以降（x64） | Mac：macOS 15以降（Appleシリコン） |
| Linux：Ubuntu 22.04以降、Debian 12以降、Fedora 36以降、Archなど（X11またはWayland、x86_64） | Apple TV：tvOS 18以降／Apple Vision Pro：visionOS 26以降 |
| Raspberry Pi OS Bookworm以降 | Android、Android TV、Google TV：Android 12以降 |
| FreeBSD 14（amd64）／Android 14以降 | Windows 10 / 11（x64）／Linux（x86_64 / arm64） |

## 3ステップで開始

1. 操作したいコンピューターに[Remio Host](https://remio.net/ja/download?ct=gh-readme-ja)をインストールします。
2. スマートフォン、タブレット、テレビ、ヘッドセット、または別のパソコンでRemioを開きます。
3. QRコードをスキャンするか、デバイスIDと6桁のPINを入力すれば接続できます。アカウントもポート転送も不要です。

## よくある質問

**Remioは無料ですか？** 時間制限も広告もアカウント登録もなく、無料で使えます。Remio Proはオプションのアップグレードです。

**アカウントは必要ですか？** 不要です。すべての端末で自分のコンピューターを一覧表示する場合と、Remio Proに登録する場合だけ必要です。

**外出先の別のネットワークからつながりますか？** はい。可能な限り直接接続し、ネットワークが許さない場合にのみ暗号化された中継サーバーを使います。

**安全ですか？** 映像、音声、入力、クリップボード、ファイルはエンドツーエンドで暗号化されます。中継サーバーにも暗号文しか見えません。

**MacBookの蓋を閉じたまま操作できますか？** はい。Appleシリコン搭載のMacで、Remio Hostの「フタを閉じてもスリープさせない」をオンにします。ダミーのHDMIプラグは不要です。

## リンク

[公式サイト](https://remio.net/ja?ct=gh-readme-ja) · [ダウンロード](https://remio.net/ja/download?ct=gh-readme-ja) · [よくある質問](https://remio.net/ja/faq?ct=gh-readme-ja) · [セキュリティホワイトペーパー](https://remio.net/ja/security-whitepaper?ct=gh-readme-ja) · [YouTube](https://www.youtube.com/@remioremotedesktop) · [サポート](mailto:support@remio.net)
