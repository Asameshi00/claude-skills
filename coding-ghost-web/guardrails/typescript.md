# GUARDRAIL（TypeScript / JavaScript）

対象、判定、結果の書き方は`../GUARDRAIL.md`に従ってください。

## 静的解析
- 型チェック（例: `tsc --noEmit`）

## リント
- リンター（例: `eslint <対象ファイル>`）
- フォーマッター（例: `prettier --check <対象ファイル>`）
- `--fix`、`--write`は付けないでください

## コーディング規約
- [ ] `any`や型アサーションで型エラーを回避していない
- [ ] `console.log`が残っていない
- [ ] Promiseの`await`やエラー処理が抜けていない
<!-- TODO: 規約を追記 -->
