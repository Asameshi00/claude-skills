# GUARDRAIL（ランタイムのC#）

対象、判定、結果の書き方は`../GUARDRAIL.md`に従ってください。

## 静的解析
- コンパイルとアナライザーの警告（例: `dotnet build <ソリューション>.sln`）
- `dotnet build`はエディタ環境でのコンパイルなので、プレイヤービルドでだけ起きるエラーは検出できません。下の規約の`UnityEditor`の項目を必ず確認してください

## リント
- フォーマッター（例: `dotnet format <ソリューション>.sln --verify-no-changes --include <対象ファイル>`）
- `--verify-no-changes`を外して実行しないでください

## コーディング規約
- [ ] `UnityEditor`名前空間を`#if UNITY_EDITOR`で囲まずに使っていない
- [ ] Inspectorに出すフィールドは`public`ではなく`[SerializeField] private`にしている
- [ ] `Update`など毎フレーム呼ばれる処理で`GetComponent`や`Find`系を呼んでいない
- [ ] 毎フレーム呼ばれる処理で不要なメモリ確保（`new`、文字列の連結、LINQなど）をしていない
- [ ] 購読したイベントを`OnDisable`や`OnDestroy`で解除している
- [ ] `UnityEngine.Object`の比較に`?.`や`??`を使っていない（破棄済みのオブジェクトを正しく判定できないため）
- [ ] コルーチンやasync処理が、オブジェクトの破棄後に動き続けない
<!-- TODO: 規約を追記 -->
