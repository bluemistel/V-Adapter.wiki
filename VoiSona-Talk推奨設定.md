# VoiSona Talk 推奨設定

> [!NOTE]
> 以下の内容は VoiSona Talk Editor Version 1.3.9.1以降で有効な設定です。
> 以前までの VoiSona Talk にはクイックエクスポートなどの一部の機能は実装されていません。

## 推奨ショートカット
V-Adapter では以下のショートカットをマクロに使用します。ショートカットを変更されている場合は以下の設定に合わせてください。
VoiSona Talk のショートカットは `編集>環境設定>ショートカット`から変更できます。
初期設定では`Ctrl+E`がクイックエクスポートに割り当てられています。
`Ctrl+R`は V-Adapter 側でマクロとして使用するためショートカットへの割り当てからは外してください。
(ややこしい場合はウィンドウ下部の「初期設定に戻す」を選択すれば元に戻せます)
<img width="638" height="497" alt="image" src="https://github.com/user-attachments/assets/269fd649-2469-4e19-8734-71ea7198729d" />

## VoiSona Talk の保存（書き出し）設定
### トラック名を「キャラクター名」に変更
トラック名を「キャラクター名」に変更して、動画編集ソフト(YMM4など)側で取り込まれるようにしておきます。
<img width="639" height="304" alt="image" src="https://github.com/user-attachments/assets/664dac01-ee04-4ed9-a174-ca0a528079c2" />

YMM4 のカスタムボイス側の「ファイル名」に記載されている名前を「キャラクター名」と同じにします。  
<img width="379" height="183" alt="image" src="https://github.com/user-attachments/assets/2935d43d-9c8e-4abd-963e-36a4058849e9" />

### 出力設定
<img width="642" height="508" alt="image" src="https://github.com/user-attachments/assets/3359daa9-75b6-46e3-b344-6df7c1276047" />

① 出力名を`%u_%T_%s`などに変更  
※ `%T` はファイル名にトラック名(キャラクター名)を含める設定のため、必ず入れてください。出力名の設定は [VoiSona Talk のヘルプ](https://manual.voisona.com/ja/talk/pc/2b6e9bc7efb18007bf95c5cb6fb1cad8#block-2b7e9bc7efb1808daae2f4ae78146600) をご確認ください。  

② クイックエクスポートの出力先に一時的な保存場所を設定する  
VoiSona Talk の音声の保存は保存後にリネームを行う処理の関係上、YMM4のカスタムボイスやPSDToolKIT系の監視場所と同じ場所を指定すると不具合が生じます。
V-Adapter はこれを回避するため、VoiSona Talk から一時的な保存場所に保存し、その後名前の変更などを行って監視場所に移動させます。  

③ クイックエクスポートするファイルに`WAV`と`テキスト`にチェックを付ける  
このチェックを付けないと音声とテキストファイルが生成されません。

④  任意で「クイックエクスポートで上書き」にチェックを付ける  

## V-Adapter の保存（書き出し）設定  
<img width="683" height="397" alt="image" src="https://github.com/user-attachments/assets/bff26605-ba59-4417-8fb9-7b05dfb392ae" />

### ①保存フォルダ (V-Adapter が見張る場所)
前項② の一時的な保存場所と同じ場所を設定してください。  
「サブフォルダも含む」にチェックを付けると以下のようなサブフォルダ側に音声を保存しても取り込まれるようになります。
```
保存フォルダ
├サブフォルダ
├サブフォルダ
```
### ②保存後の整理 (後処理) 
<img width="636" height="246" alt="image" src="https://github.com/user-attachments/assets/60eb8af9-7d51-41f2-ab2c-7a400cbfdbea" />

「保存されたファイルを整理する」にチェックを付けると、元のファイル名を変更してからフォルダ監視場所に移動させることができます。  
VoiSona Talk ではトラック名に話者名を含める設定のため、ファイル名を変更しなくても動作します。  
- 変更しない
- 日時 + 話者名 + 元のファイル名
- 日時 + 元のファイル名
- カスタム
の3種類の設定ができます。  
※ 話者名の付加は AviUtl系 でのみ動作します  

### ③整えた後の置き場所
<img width="637" height="163" alt="image" src="https://github.com/user-attachments/assets/0aa12f06-dedf-42ac-9a7c-3ba0a4ffcd8a" />

②が有効な場合、保存されたwav, txtファイルを監視場所に移動させます。①とは別の場所を指定してください。  
YMM4のカスタムボイス監視場所にはここを設定してください。

## V-Adapter での対象アプリ登録値（目安）
「対象アプリ管理」での登録の目安です。確実なのは **「実行中ウィンドウから取得」** での登録です。

> [!CAUTION]
> お使いのPC環境によってはデフォルト環境で動作しない場合があります。
> この場合のみ`設定>対象アプリ`から「対象アプリ管理」を開いて実行環境を設定し直してください。

| 項目 | 値（目安） |
|------|-----------|
| プロセス名 | `VoiSona Talk` |
| ウィンドウタイトル | `VoiSona Talk Editor` |
| ウィンドウクラス | `JUCE_...`（起動ごとに変化するため取得を推奨。本アプリは正規化して照合します） |
| 実行ファイル（exe） | `C:\Program Files\Techno-Speech\VoiSona Talk\VoiSona Talk.exe` |
| 座標モード | 相対 |

## 連携時の注意
- JUCE 製アプリのため、複合キーはスキャンコード送信で対応しています。

---
共通の考え方は [[合成音声ソフトの設定]]、対象アプリ登録の手順は [[基本的な使い方]] を参照してください。
