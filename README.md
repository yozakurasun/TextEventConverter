# TextEventConverter（Excel → JSON → ScriptableObject 変換ツール）

ゲーム内のシナリオなどで使うテキストデータを、プランナーが Excel で編集し、そのまま Unity で使えるデータに変換するツールです。

| 項目 | 内容 |
| --- | --- |
| 制作環境 | Excel / VBA（JSON 出力マクロ）、Unity / C#（Editor 拡張） |
| 制作期間 | Excel・VBA マクロ：10日／Editor 拡張：10日 |
| 担当 | 個人制作（設計・実装すべて本人） |

## データの流れ

1. **Excel**：プランナーがテキストデータを入力（`TextDatas_Template.xlsm`）
2. **VBA マクロ**：1行目を項目名として、各行を JSON に書き出し（`Module1.bas`）
3. **TextEventConverter**：JSON を場面（DialogueType）ごとに分けて ScriptableObject へ変換

## 主な機能

- Excel：入力内容がわかるようにセルにメモを入れ、データ追加を簡単にするリストシートを用意
- VBA：シートの最終行・最終列を自動で取得し、全行を UTF-8（BOM なし）の JSON として保存
- Editor 拡張：メニュー「Tools/TextEventConverter」から開き、JSON と変換先を指定してボタン一つで変換
- 場面の種類や表示速度の値が不正な場合は、警告を出して既定値で処理を続ける

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `TextDatas_Template.xlsm` | テキストデータ管理用の Excel（マクロ付き） |
| `Module1.bas` | Excel のデータを JSON に書き出す VBA マクロ |
| `Editor拡張/Editor/TextEventConverter.cs` | JSON を ScriptableObject に変換する EditorWindow |
| `Editor拡張/Dialogue/Domain/` | 変換先の ScriptableObject（`DialogueTextDatas`）、話者データ、各種 Enum |
| `Editor拡張/Dialogue/Presentation/` | 変換したデータを使って会話を表示する処理 |

## 工夫した点

- VBA は初めて使う言語だったため、変数の宣言や For 文・If 文などの基礎から学んで実装しました。
- プランナーが Unity を触らずにデータを追加・修正できるよう、Excel 側の入力しやすさを重視しました。

## 作者

保坂 雅樹（yozakurasun）
- GitHub：https://github.com/yozakurasun
- ポートフォリオ：https://2450dg0013.weebly.com/
