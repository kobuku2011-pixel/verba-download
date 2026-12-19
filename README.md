<p align="center">
  <img src="images/hero.png" alt="Verba — 話した言葉が、残る時代へ。" width="100%">
</p>

<h1 align="center">Verba</h1>

<p align="center">
  <b>声はPCの外に出さず、その場で文字にする日本語の音声入力。</b><br>
  キーを2回叩いて話すと、いま入力中のアプリのカーソル位置に文字が入ります。
</p>

<p align="center">
  <a href="https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.2.0/Verba-Setup-1.2.0.exe"><b>⬇ Windows版（v1.2.0・約160MB）</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.2.0/Verba-1.2.0-arm64.dmg"><b>⬇ Mac版・Appleシリコン（約170MB）</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.2.0/Verba-1.2.0-x86_64.dmg"><b>⬇ Mac版・Intel（約170MB）</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/kobuku2011-pixel/verba-download/releases">すべての版</a>
  &nbsp;·&nbsp;
  <a href="https://verba-delta-nine.vercel.app">スマホで録る</a>
</p>

---

## できること

| | |
|---|---|
| 🎙 **どのアプリでも、話せば書ける** | メール、チャット、Word、ブラウザの入力欄。カーソルがあるところなら、どこにでも入ります。 |
| ✍ **句読点と数字を整える** | 句読点を補い、数字は算用数字に（十五時 → 15時、第九条の二 → 第9条の2）。 |
| ↩ **声で直す** | 「改行」「まる」「てん」で記号に。「取り消して」で直前の口述を消せます。 |
| 📖 **辞書で名前を覚える** | 化けた字をなぞって選ぶと、その場で辞書に登録。人名や社名が化けにくくなります。 |
| 🗒 **ノートと下書き** | ショートカットで新しいノートを作ってすぐ録音。下書きなら、入れる前に止めて選べます。 |
| 🔒 **クラウドに送らない** | 音声認識はPCの中だけ。GPUも、使い始めたあとのインターネット接続も要りません。 |

### 録音ファイルの文字起こし（v1.1.0〜）

会議やボイスメモの録音ファイル（M4A・MP3・WAV・動画）を Verba の画面に置くと、PCの中で文字にします。7分ほどの録音なら十数秒。段落ごとに録音の時刻が付き、押すとその場所から聞き直せます。

<img src="images/scribe.png" alt="文字起こしの画面" width="100%">

### スマホで録って、PCで文字に

iPhoneのSafariで [録音画面](https://verba-delta-nine.vercel.app) を開くだけ。インストールは要りません。録った音声はAirDropやファイルでPCへ送り、Verba の「文字起こし」に置けば時刻つきの本文になります。

<img src="images/phone.png" alt="スマホの録音画面" width="100%">

> 録音中は画面を点けたままにしてください。文字メモはiPhoneの音声認識を使うため、音声がAppleに送られる場合があります。外に出したくない会話は、iPhoneのボイスメモで録って Verba に置いてください。

## ダウンロード

| 版 | 公開 | Windows | Mac | 主な変更 |
|---|---|---|---|---|
| **1.2.0**（最新） | 2026年12月 | [Verba-Setup-1.2.0.exe](https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.2.0/Verba-Setup-1.2.0.exe) | [Appleシリコン](https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.2.0/Verba-1.2.0-arm64.dmg) / [Intel](https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.2.0/Verba-1.2.0-x86_64.dmg) | Mac版を公開 |
| 1.1.0 | 2026年12月 | [Verba-Setup-1.1.0.exe](https://github.com/kobuku2011-pixel/verba-download/releases/download/v1.1.0/Verba-Setup-1.1.0.exe) | 1.2.0 をお使いください | 録音ファイルの文字起こし（時刻つき、押すとそこから聞ける） |
| 1.0.0 | 2026年10月 | 1.2.0 をお使いください | 1.2.0 をお使いください | 最初の公開版 |

新しい版に入れ替えるときは、Windows は新しい Setup を実行し、Mac は新しい Verba で置き換えるだけです。設定・辞書・ノート・口述の記録はそのまま残ります。

## 動作環境

### Windows

| | |
|---|---|
| OS | Windows 10 / 11（64ビット） |
| CPU | Core i5 第8世代程度で十分（GPUは不要） |
| 空き容量 | 約500MB（音声モデルを含む） |
| 権限 | 管理者権限は不要 |
| その他 | マイク。Pythonなどの追加ソフトは不要 |

### Mac

| | |
|---|---|
| OS | macOS 13 Ventura 以降 |
| CPU | Appleシリコン（M1以降）/ Intel |
| 空き容量 | 約1GB（音声モデルを含む） |
| 許可 | マイク・アクセシビリティ・入力監視 |
| その他 | マイク。メニューバーに常駐します |

## はじめかた

### Windows

1. **Verba-Setup.exe** をダウンロードして、ダブルクリックします。
2. 「WindowsによってPCが保護されました」と出たら、**「詳細情報」→「実行」** で進めます（コード署名をしていないため、初回だけ表示されます）。
3. タスクトレイにアイコンが出たら準備完了です。文字を入れたいアプリをクリックして、**左Alt を2回** 叩いて話してみてください。

| 合図 | Windows | 動き |
|---|---|---|
| キーを2回叩く | 左Alt ×2 | 話して黙ると入る |
| 押している間だけ | Ctrl + Alt + Space | 離すと入る |
| 下書き | Ctrl + Shift + D | 入れずに止めておき、あとで選ぶ |
| ノート | Ctrl + Alt + M | 新しいノートを作って、すぐ録音 |

### Mac

1. M1以降のMacは **Appleシリコン**、それより前のMacは **Intel** の .dmg をダウンロードします（アップルメニュー →「このMacについて」の「チップ」で分かります）。開いたら **Verba** を「アプリケーション」へ引きずって入れます。
2. 初回は「開けません」「確認できません」と出るので **「完了」** を押し、システム設定 →「プライバシーとセキュリティ」の下の方にある **「このまま開く」** を押してパスワードを入れます（Appleの署名をしていないため、初回だけ表示されます）。
3. システム設定 →「プライバシーとセキュリティ」で、Verba に **マイク・アクセシビリティ・入力監視** を許可します。一覧に無ければ「＋」から Verba を選びます。
4. 許可したら Verba を起動し直します。メニューバーにアイコンが出たら、**左option を2回** 叩いて話してみてください。
5. 新しい版に入れ替えたときは、Macが別のアプリとして扱うため、3つの許可の一覧で Verba を「−」で外し、もう一度許可してください。

| 合図 | Windows | Mac | 動き |
|---|---|---|---|
| キーを2回叩く | 左Alt ×2 | 左option ×2 | 話して黙ると入る |
| ノート | Ctrl + Alt + M | control + command + M | 新しいノートを作って、すぐ録音 |

キーはどれも設定で変えられます。Macでは「押している間だけ」と「下書き」のキーは設定で決めます。

## 守秘について

- 音声はファイルに書きません。文字にしたら捨てます。
- 文字にするのも、整えるのも、このPCの中だけです。
- 設定の画面は自分のPCから（127.0.0.1）だけ開けます。
- 口述の記録とノートは、平文でPCに残ります（Windowsは `%APPDATA%\verba`、Macは `~/Library/Application Support/verba`）。記録は設定で切れます。

## アンインストール

Windowsは「設定」→「アプリ」から Verba をアンインストールします。Macは「アプリケーション」から Verba をゴミ箱へ移します。どちらも設定や記録は残るので、要らなければ上のフォルダを消してください。

---

<p align="center"><i>Verba volant, scripta manent.</i> ― 話した言葉は飛び去り、書いた言葉は残る。<br>
その格言を裏返して、<b>Verba manent.</b>（話した言葉が、残る）</p>

<p align="center"><sub>このリポジトリはダウンロード用の置き場です。インストーラーだけを置いています。</sub></p>
