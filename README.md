<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="ShiningWank0 — self-hosted, local-first software" src="assets/header-light.svg" width="100%">
</picture>

データを自分の手元に置いたまま使えるソフトウェアを作っています。自分のサーバーで動かすもの、ネットワークなしで動くものが中心です。

I build software that keeps your data on machines you own — things you host yourself, and things that work offline.

## 作っているもの · Projects

| | |
| --- | --- |
| **[Omni Money](https://github.com/ShiningWank0/Omni_Money)**<br><sub>Go</sub> | 現金・口座・カードの取引を、レシートやメモと一緒に記録する家計簿。デスクトップ版と、自分のサーバーに置く版があります。<br><sub>A household ledger for your desktop or your own server.</sub> |
| **[Illumia](https://github.com/ShiningWank0/Illumia)**<br><sub>Rust</sub> | イラストに特化したセルフホストの画像ビューア。漫画のページ順の管理、重複の整理、暗号化した非表示フォルダ。<br><sub>A self-hosted viewer for illustrations and manga.</sub> |
| **[anime_character_recognize](https://github.com/ShiningWank0/anime_character_recognize)**<br><sub>Python</sub> | 学習データにないキャラクターでも、同じキャラクターの画像を見つけてまとめます。自信がないときは「判定不能」と返します。<br><sub>Open-set character clustering that can say “not sure”.</sub> |
| **[Kasumi](https://github.com/ShiningWank0/Kasumi)**<br><sub>Swift</sub> | 画像と PDF にモザイクや切り抜きをかける macOS アプリ。処理はすべて手元で行い、通信はしません。<br><sub>A macOS image and PDF editor that never touches the network.</sub> |
| **[warpgate](https://github.com/ShiningWank0/warpgate)** (fork)<br><sub>Rust</sub> | 踏み台サーバー [Warpgate](https://github.com/warp-tech/warpgate) のフォーク。日本語の画面、AI エージェント用のアカウント、操作の制限と、その決まりの機械的な検証を足しています。<br><sub>A fork of the Warpgate bastion with a Japanese UI, accounts for AI agents, and access rules checked by proofs.</sub> |

## 大事にしていること · Principles

- **データは手元に** — 保存先は自分の PC か自分のサーバー。<br><sub>Your data stays on your machines.</sub>
- **AI には必要な分だけ** — AI に渡すのは下書きや期限つきの権限まで。決めるのは人。<br><sub>AI gets drafts and time-limited access; people decide.</sub>
- **わからないときは、わからないと返す** — 当て推量で埋めない。<br><sub>Refuse rather than guess.</sub>

<sub>Rust · Go · Python · Swift</sub>
