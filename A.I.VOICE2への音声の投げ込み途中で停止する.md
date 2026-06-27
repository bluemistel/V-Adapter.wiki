A.I.VOICE2への音声の投げ込み途中、以下の画面で停止する場合があります。
<img width="862" height="498" alt="image" src="https://github.com/user-attachments/assets/cf486265-4166-4cad-aa96-3e767d02df5a" />

V-AdapterのA.I.VOICE2の保存処理は、この画面の時命名規則側に表示される`{Character}`という文字を画面から認識(OCR)すると、書き出しを実行ボタンを押すようにしています。  
これはYMM4のカスタムボイスが「ファイル名の`{キャラクターの名前}`」を取り込んで自動で音声を投げ込んでいるからです。

もし`{Character}`が表示されていない場合、A.I.VOICE2側の命名規則側を変更してください。  
<img width="842" height="274" alt="2026-06-28_05h40_02" src="https://github.com/user-attachments/assets/90813c17-b33d-4b83-beac-d22a475e1e6d" />  
<img width="762" height="394" alt="image" src="https://github.com/user-attachments/assets/2efabd9d-24d7-4748-ba02-ffebb1097bf3" />

## OCR機能について
管理者権限で動作する合成音声ソフトを操作する場合は、V-Adapter も「管理者として実行」してください。
> 恐らくそんな環境はないと思いますが…

Windows の OCR 言語機能（日本語）を追加してください（設定 → 時刻と言語 → 言語と地域 → 日本語 → 言語オプション → オプション機能）。
> もし英語のみの環境で使用する場合はWindowsの言語に`日本語`を追加する必要があります

## 別の方法を使用する場合、上記を確認しても動かない場合

上記の方法を使っても動かない、または、命名規則側を変更したくない場合、対象のマクロを編集してOCRを使わない方法に切り替えることも可能です。

ただお使いのウィンドウのサイズや解像度によっては調整が必要な場合があります。  
**※マクロは複製してバックアップを取ることをオススメします※**

<img width="543" height="307" alt="2026-06-28_06h01_40" src="https://github.com/user-attachments/assets/79a66c66-4cbb-4f4f-962a-bdaf6c46eeda" />

以下の手順から作成したOCRを使わない形式のマクロは以下からダウンロードできます。  
[ダウンロード](https://drive.google.com/file/d/18FwSd3lNDtmDqdwGBE-VDFELtDah_BUf/view?usp=drive_link)

上記からダウンロードしたマクロをV-Adapterの`操作`>`インポート`から取り込めます。

### マクロを自作する場合

1. A.I.VOICE2を音声保存前の画面で止める

<img width="862" height="498" alt="image" src="https://github.com/user-attachments/assets/61128357-93a5-4d98-8dbf-c2819a08d2f4" />

2. V-Adapterの「音声の保存」マクロをダブルクリックして編集画面に入る

3. `A.I.VOICE2`を選択し、右側の`追加`から`クリック`を選択する

<img width="503" height="272" alt="image" src="https://github.com/user-attachments/assets/65ab0837-108d-48b5-93ef-f22c63fe3a6f" />

4. `クリック`の命令を編集し、基準位置を「中央」に変更してから「座標を取得」をクリック

5. 1.で止めているA.I.VOICE2の「書き出しを実行」をクリックして座標を取得する

<img width="446" height="417" alt="image" src="https://github.com/user-attachments/assets/76380eec-ffe2-4a57-9a3b-72b5c669c4da" />

6. `クリック`の命令を`テキスト表示待ち`の部分と「↑上へ」ボタンを押して入れ替える

7. `テキスト表示待ち`の命令を削除する
<img width="506" height="281" alt="image" src="https://github.com/user-attachments/assets/24ec5da0-a15f-4af5-a30f-cdd9871e5698" />

8. `待機`命令を追加する(ウィンドウの切り替え時間を待つため)

<img width="495" height="226" alt="image" src="https://github.com/user-attachments/assets/5ba4b0a7-3c72-4ee0-9671-f72a51b5687e" />

9. ウィンドウが表示されたらOKで閉じる

<img width="446" height="194" alt="image" src="https://github.com/user-attachments/assets/10bca2a2-a037-45cb-8337-15e72471d8ff" />

10. `待機`命令を`クリック`より上に移動させる

<img width="387" height="138" alt="image" src="https://github.com/user-attachments/assets/bae2b31a-ef15-4d7a-b78f-488ce74f5e59" />

11. 「OK」ボタンを押してマクロを保存する

これでOCR機能が使えない環境でも動作するマクロに変更できます。  
待機時間はPCの性能によって変わってしまうため、標準の500msでも動かない場合はお手元の環境で調整してください。