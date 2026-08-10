不具合動作を確認した場合、アプリ下部の「実行ログ」を開くとアプリがどこで失敗しているかを確認できます。
<img width="728" height="151" alt="image" src="https://github.com/user-attachments/assets/c536d00e-37db-4feb-9f61-fa0d082d1f55" />

この上で以下をご確認ください。

## ①デフォルトショートカットから変更している
VOICEPEAKのマクロ動作に使用しているショートカットキーはすべてデフォルトのものです。
V-Adapterの音声保存には「Ctrl+Shift+M」をデフォルトで使用しているため、変更している場合は初期設定に戻してください。
https://www.ah-soft.com/voice/manual/06_setting.html

## ②ファイルダイアログを別のアプリで隠している

## ③ダイアログ内の文字を文字認識機能で読み取れない
VOICEPEAKのマクロ動作には文字認識機能(OCR)を用いており、お使いの表示状態(フォントの変更等も含める)で正しく認識されないことがあり得ます。
<img width="742" height="399" alt="image" src="https://github.com/user-attachments/assets/badfa2bd-2de3-4c3e-bed9-297af244d235" />

この場合はOCR不使用のマクロを別にお使いいただくと改善される可能性があります。
[音声の保存（OCR不使用）.zip](https://github.com/user-attachments/files/30876287/OCR.zip)


### マクロのインポート方法
「音声の保存（OCR不使用）.zip」を解凍しておきます。
アプリの `操作`を開き、「インポート」を押します。
<img width="559" height="176" alt="image" src="https://github.com/user-attachments/assets/405337e1-76af-41c1-b11d-e5d33d17e5f6" />

開いたダイアログから「音声の保存（OCR不使用）.vamacro」を選んでインポートします。

ダブルクリックからお好きなショートカットキーなどを設定可能です。
<img width="431" height="207" alt="image" src="https://github.com/user-attachments/assets/a46c319b-f3f6-41cd-9aac-421433ea2d8b" />
