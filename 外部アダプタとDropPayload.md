# 外部アダプタと DropPayload（上級者向け）

V-Adapter の投げ込みは、**編集ソフトに依存しない中核**と、**差し替え可能なアダプタ**に分かれています。
これにより、AviUtl / AviUtl2 以外の編集ソフト（Premiere / DaVinci 等）へも、本体を変更せずに対応を追加できます。

```
[wav+txt 検知] → [話者ルーティング] → DropPayload（中立契約）
                                      → アダプタ（差し替え可能）
                                        ├ 組込 gcmz（AviUtl / AviUtl2）
                                        └ 外部コマンド（payload.json をコマンドへ渡す）
```

## DropPayload（中立フォーマット）
検知結果は、編集ソフト非依存の **DropPayload** に正規化されます。fps 依存の具体値（フレーム数など）は持たず、
「意図」だけを表現します（具体値はアダプタ側が算出）。

主なフィールド:
- `files[]` … 役割付きファイル（`audio` / `subtitle`）とパス
- `speaker` … 解決済みの話者名
- `routing.trackHint` … 希望トラック（レイヤー）番号
- `timing.advanceToItemEnd` … 投入後に終端へシークする意図

詳しいスキーマと契約は、リポジトリの仕様ドキュメントを参照してください。
- 日本語: [docs/drop-payload-spec.md](https://github.com/bluemistel/V-Adapter/blob/main/docs/drop-payload-spec.md)
- English: [docs/drop-payload-spec.en.md](https://github.com/bluemistel/V-Adapter/blob/main/docs/drop-payload-spec.en.md)

## 外部アダプタ（コマンド）モード
「連携設定」で **「外部アダプタ（コマンド）」** を選ぶと、検知した音声・字幕を一時 `payload.json`（UTF-8）に
書き出し、設定したコマンドを実行します。`{payload}` が payload.json のパスに置換されます。

- 例: `python davinci_import.py {payload}`
- 終了コード 0 を成功、非 0 を失敗とみなします。
- stdout の末尾に `{ "success": true, "message": "..." }` があれば、それを優先します。

編集ソフト固有の取り込み処理は、この外部スクリプト側で実装します。これにより、有志がアウトオブツリーで
各編集ソフト向けアダプタを作成・配布できます。

> この機能は、疎結合な設計が成立することを確認するための**参照実装**です。
> 常駐型（stdio JSON-RPC）アダプタや、具体的な Premiere / DaVinci アダプタ本体は今後の課題です。
