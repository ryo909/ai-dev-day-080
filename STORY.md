# Day080 Story — Bill Split Receipt Bridge

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day080専用にテーマをseed固定して再生成時の見た目を安定化
- utility用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: bill_split_receipt_bridge
- Mechanic: budget_trim
- Input/Output: receipt_items -> settlement_map
- Audience Promise: 会計の気まずさを数字と理由で短く済ませられる。
- Publish Hook: 品目、食べた人、共有度を入れると、支払い額と説明できる橋が一画面で出る。
- Complexity Tier: medium
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day080｜割り勘レシート橋
割り勘の支払い額を決めるツールです。
