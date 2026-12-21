---
name: coding-ghost
description: ハーネスエンジニアリングでコーディングをする。issueや指示をもとにUnityまたはweb（フロントエンド、バックエンド）の実装を、goalの作成 → 実装 → チェックの流れで進めるときに使用する
allowed-tools:
  - Read
  - Skill(coding-ghost-unity)
  - Skill(coding-ghost-web)
---

## やること
- GOALに沿ってコーディングをしてください

## フロー
AGENTS.mdとGUARDRAIL.mdは、1で遷移したskill（coding-ghost-unityまたはcoding-ghost-web）の中にあるものを使ってください。
goalsの場所は、webの場合は`~/.claude/skills/coding-ghost-web/goals/`、unityの場合は`~/.claude/skills/coding-ghost-unity/goals/`です。

1. AskUserQuestionを使って、私にUnityの実装かwebの実装かを尋ねてください
  - unityの場合coding-ghost-unityのskillに遷移してください
  - web（フロントエンド、バックエンド）の場合coding-ghost-webのskillに遷移してください
2. issue及び指示を読んで、このskillのGOAL.mdに沿ってやることを3つまで記載して、goalsの中にリポジトリ名-issueNo.mdを作成してください
  - issueがない場合はリポジトリ名-作業内容.mdにしてください
  - 同じ名前のgoalがすでにある場合は、上書きせずに続きから進めてください
3. 作成したgoalをもとに、AGENTS.mdに従ってコーディングを進めてください
4. GUARDRAIL.mdをもとに実装した箇所をチェックしてください、チェックに失敗した箇所をもとに再度3を行ってください。失敗したことはgoalの失敗したことに書いてください
  - 同じ項目に3回失敗した場合は、繰り返すのをやめて状況を私に報告してください
5. GUARDRAIL.mdのチェックをクリアした場合、実装を完了とします
  - 変更したファイルとチェック結果を私に報告してください。未実施の項目がある場合は、完了とせずにその項目を伝えてください
