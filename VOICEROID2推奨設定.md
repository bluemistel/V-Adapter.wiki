# VOICEROID2（AITalk5系）推奨設定

VOICEROID2 は他の対応ソフトと違い、**ファイル名に話者名を含める命名規則を持たず**、
「名前を付けて保存」ダイアログに前回のファイル名がそのまま出ます。そのため V-Adapter 側で
UI からキャラクター名・本文を取得し、保存ダイアログのファイル名を書き換えます。

> VOICEROID+EX / ガイノイドTalk など、同じ AITalk5 系のソフトも同様の手順で設定できます。(持ってないのでテストはできてません…)

## 1. VOICEROID2 側の事前設定
- **1つのファイルに書き出す** … 選択 
- **音声保存時に毎回設定を表示する** … OFF（設定ダイアログを挟まず、直接「名前を付けて保存」を出すため）。
- VOICEROID2 の**テキスト同時保存** … OFF（字幕 `.txt` は V-Adapter が UTF-8 で書き出します）。
<img width="530" height="473" alt="image" src="https://github.com/user-attachments/assets/627769c1-5bc8-451e-837b-0ef0a00aedab" />

## 2. 対象アプリの登録（インストール先がデフォルトなら不要）
「対象アプリ管理」での登録の目安です（同梱テンプレートあり）。

| 項目 | 値 |
|------|-----|
| プロセス名 | `VoiceroidEditor` |
| ウィンドウタイトル | `VOICEROID2` |
| 実行ファイル（exe） | `C:\Program Files\AHS\VOICEROID2\VoiceroidEditor.exe`（キャラ製品ごとにパスが異なる場合は「参照」で指定） |
| 座標モード | 相対 |

## 3. 連携設定 → 「VOICEROID2 (AITalk5系) オプション」
「連携設定」を開き、折りたたみの **「VOICEROID2 (AITalk5系) オプション」** を展開します。
- **有効にする** にチェック。
- **キャラクター別 保存先** に、UI に表示されるキャラクター名と保存先を追加します。

### 共通設定
<img width="657" height="363" alt="image" src="https://github.com/user-attachments/assets/66cbac3e-90f4-47d7-9f38-45dae0c67e1f" />

### YMM4 設定
- マクロ動作ベース(YMM4): 明示フォルダ（「保存先を参照…」）。
<img width="646" height="222" alt="image" src="https://github.com/user-attachments/assets/d754623f-f9f6-4bdd-935d-8954150a09d5" />

### AviUtl / AviUtl2 設定
- そのモードの**監視フォルダ番号**（0 起点）とVOICEROID2の監視フォルダ番号を合わせる。
   - 保存先は、後述の保存 `.wav` と字幕 `.txt` が同じフォルダに揃うよう、**VOICEROID2 の保存先＝この保存先**に合わせてください。
- 話者ルールに追加する。
<img width="651" height="509" alt="image" src="https://github.com/user-attachments/assets/38b0b479-73c1-40b6-8bac-2b41f9843422" />



## 4. うまくいかないとき
- 「UI要素からテキストを取得できませんでした」→ 取得位置を取り直す（右上の名前表示が確実）。
- 「使えない文字」エラー（保存ダイアログ）→ ファイル名欄にフルパスを入れています。命令「保存ファイル名の書き換え」の
  「フォルダを含める」を **OFF**（既定）にし、VOICEROID2 の保存先を監視フォルダに合わせてください。
- 字幕が別フォルダに出る → VOICEROID2 の保存先と、連携設定の VOICEROID2 保存先を一致させます。

---
命令の詳細は [[マクロ命令一覧]]、共通の考え方は [[合成音声ソフトの設定]] を参照してください。
