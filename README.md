# code-learning

プロジェクトのソースコードを学ぶためのプラグイン。

- `/code-learning:read` — 1つの操作を物語のように、概要から詳細へ、クイズを出しながら一緒に読む
- `/code-learning:quiz` — 物語に沿ってクイズを出し、理解の穴を見つけて復習予定を記録する
- `/code-learning:map` — 全体マップ(HTML)を作る
- `/code-learning:pause` — 中断してノートを残し、次回続きから始める
- `/code-learning:focus` / `level` / `refresh` — 重点 / 経験レベル / プロファイル全体を選び直す
- `/code-learning:help` — 使い方と今の学習状況を表示する

学習ファイルはプロジェクトの `.claude/` に作られる(プロファイル、クイズの記録、ノート)。`.gitignore` に `.claude/code-learning*` と `.claude/code-quiz-journal.md` を足すのがおすすめ。

## インストール(Claude Code)

```
/plugin marketplace add rickhagi/code-learning
/plugin install code-learning@rickhagi
```
