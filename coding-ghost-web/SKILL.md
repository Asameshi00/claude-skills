---
name: coding-ghost-web
description: webの実装（フロントエンド、およびPythonやGoなどのバックエンド）をハーネスエンジニアリングで進める。coding-ghostからwebの実装として分岐したとき、または/coding-ghost-webで直接呼ばれたときに使用する
allowed-tools:
  - Read
  - Grep
  - Glob
  - Edit
  - Write
  - Bash
  - PowerShell
disallowed-tools:
  - Bash(git add *)
  - Bash(git -C * add *)
  - Bash(git -c * add *)
  - Bash(git commit *)
  - Bash(git -C * commit *)
  - Bash(git -c * commit *)
  - Bash(git push *)
  - Bash(git -C * push *)
  - Bash(git -c * push *)
  - Bash(git merge *)
  - Bash(git -C * merge *)
  - Bash(git -c * merge *)
  - Bash(gh pr merge *)
  - PowerShell(git add *)
  - PowerShell(git -C * add *)
  - PowerShell(git -c * add *)
  - PowerShell(git commit *)
  - PowerShell(git -C * commit *)
  - PowerShell(git -c * commit *)
  - PowerShell(git push *)
  - PowerShell(git -C * push *)
  - PowerShell(git -c * push *)
  - PowerShell(git merge *)
  - PowerShell(git -C * merge *)
  - PowerShell(git -c * merge *)
  - PowerShell(gh pr merge *)
  - Read(**/.env)
  - Read(**/.env.*)
  - Read(//**/.env)
  - Read(//**/.env.*)
  - Edit(**/.env)
  - Edit(**/.env.*)
  - Edit(//**/.env)
  - Edit(//**/.env.*)
---

## やること
- webのコーディングを、goalの作成 → 実装 → チェックの順で進めてください

## 使うファイル
| ファイル | 役割 |
|---|---|
| `../coding-ghost/SKILL.md` | 共通のフロー |
| `../coding-ghost/GOAL.md` | goalの雛形 |
| `AGENTS.md` | 実装するときのルールと禁止事項 |
| `GUARDRAIL.md` | 実装した箇所のチェック項目（全言語に共通） |
| `guardrails/` | 言語ごとのチェック項目。対象の言語のものだけを読む |
| `~/.coding-ghost/goals/` | 作成したgoalの置き場所 |

## フロー
1. `AGENTS.md`と`GUARDRAIL.md`を読んでください
2. `../coding-ghost/SKILL.md`のフローを2から進めてください（分岐は済んでいるので1は不要です）
