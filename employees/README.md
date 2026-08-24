# Employee Codex Instances

各社員は `employees/<person>/.codex` を専用の `CODEX_HOME` として使用する。社員ディレクトリ自体を作業場所にはせず、担当するプロジェクトをCodexのカレントディレクトリとして起動する。

これにより、Codexは次の順で指示を読み込む。

1. `employees/<person>/.codex/AGENTS.md` — 人格・個人責務
2. リポジトリルートの `AGENTS.md` — Serendica全社規約
3. 対象プロジェクトまでの `AGENTS.md` — 案件固有規約

社員の `AGENTS.md` は所属部署の `agents/<role>/AGENTS.md` と `README.md` を作業前に読むよう要求する。会社・部署・プロジェクト規約は人格上の好みより優先する。

## 起動

この運用は、公式に `CODEX_HOME` を切り替えられるCodex CLIを基準にする。Desktop appの複数ウィンドウを社員分離の境界として扱わない。

```sh
./bin/codex-employee <employee> <project-directory>
```

例:

```sh
./bin/codex-employee haru-tanaka projects/example
./bin/codex-employee mei-kobayashi projects/example
```

初回は社員ごとの認証が必要になる場合がある。

```sh
./bin/codex-employee <employee> --login
```

認証情報、セッション、ログなどの実行時データは `.gitignore` で除外する。`AGENTS.md` と `config.toml` だけをGit管理する。秘密情報を手作業でコピーしたりコミットしたりしない。

## 運用上の前提

- 対象プロジェクトはSerendicaのGitルート配下に置く。
- 新規プロジェクトは `projects/_template` の構成と指示書を基準にする。
- 一つのタスクに project ID、task ID、担当、レビュー担当を割り当てる。
- 同じファイルを複数社員が同時編集しない。
- 重要な合意、仕様変更、承認、ブロック、引継ぎはプロジェクト内へ記録する。
- 社員インスタンス間の通信機能は実行環境に依存する。通信内容が会話だけに残らないよう、決定と引継ぎをプロジェクトの記録へ反映する。
