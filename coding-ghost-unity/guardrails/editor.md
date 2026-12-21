# GUARDRAIL（エディタ拡張のC#）

対象、判定、結果の書き方は`../GUARDRAIL.md`に従ってください。

## 静的解析
- コンパイルとアナライザーの警告（例: `dotnet build <ソリューション>.sln`）
- エディタ用のプロジェクト（`Assembly-CSharp-Editor.csproj`やEditor用asmdefの`.csproj`）にも警告が出ていないことを確認してください

## リント
- フォーマッター（例: `dotnet format <ソリューション>.sln --verify-no-changes --include <対象ファイル>`）
- `--verify-no-changes`を外して実行しないでください

## コーディング規約
- [ ] `Editor/`フォルダの中、またはプラットフォームがEditorだけのasmdefに置いている。そうでない場合は`#if UNITY_EDITOR`で囲んでいる
- [ ] ランタイムのコードからエディタ拡張のクラスを参照していない
- [ ] アセットを変更したときに`EditorUtility.SetDirty`や`Undo`を使い、変更が保存される
- [ ] `EditorApplication.update`などに登録したコールバックを解除している
- [ ] `AssetDatabase`の重い処理を`OnGUI`など頻繁に呼ばれる処理の中で呼んでいない
<!-- TODO: 規約を追記 -->
