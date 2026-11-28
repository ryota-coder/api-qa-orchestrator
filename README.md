# api-qa-orchestrator

## このプロジェクトの目的

API仕様ファイルを1つ渡すだけで、「仕様の整理」と「テスト観点の整理」をまとめて行えるようにすることが目的です。既存の2つのサブエージェント（api-explorer、test-designer）を、Claude Code の Skill から順番に呼び出します。

## 役割

| 名前 | ファイル | 役割 |
|---|---|---|
| Skill `api-qa` | `.claude/skills/api-qa/SKILL.md` | 進行役。2つのサブエージェントを順に呼び出し、結果をまとめてチャットに出す |
| api-explorer | `.claude/agents/api-explorer.md` | 仕様ファイルを読み、エンドポイントごとに入力項目・出力・制約を整理する。矛盾や曖昧な点も指摘する |
| test-designer | `.claude/agents/test-designer.md` | 整理結果をもとに、正常系・異常系・境界値・仕様で不明な点を表にまとめる |

2つのサブエージェントは、それぞれ元のプロジェクトから内容を変えずにコピーしています。

## 実行フロー

```
/api-qa <仕様ファイル>
   │
   ├─ 1. api-explorer   … 仕様ファイルを読んで整理する
   │        │
   │        ▼ 整理結果（テキスト）をそのまま渡す
   │
   ├─ 2. test-designer  … 整理結果からテスト観点を出す
   │
   └─ 3. チャットに出力
          ## 1. API仕様の整理（api-explorer の結果）
          ## 2. テスト観点（test-designer の結果）
```

- サブエージェントの結果は要約や加工をせず、そのまま出力します
- ファイルの作成や編集はしません
- 仕様ファイルのパスを指定しなかった場合は、何も実行せずにパスの指定を求めます

## 使い方

1. このディレクトリで Claude Code を起動します。
2. `/api-qa` の後ろに仕様ファイルのパスを付けて実行します。
3. 結果がチャットに2部構成で出力されます。

## 実行コマンド

```sh
cd /Users/ryota/Documents/ai-dev/api-qa-orchestrator
claude
```

Claude Code の中で、次を実行します。

```
/api-qa samples/todo-api.yaml
```

`samples/todo-api.yaml` は動作確認用のサンプル仕様です（OpenAPI 3.0.3、3エンドポイント）。

## 今回のMVP範囲

- 既存の api-explorer と test-designer をコピーして使う
- Skill `api-qa` で、2つを api-explorer → test-designer の順に呼び出す
- 結果はチャットへの出力のみ
- `samples/todo-api.yaml` で一連の流れが動くことを確認した

## Parking Lot

今回は扱わず、後で検討する項目です。

- 結果をファイルに保存すること
- サブエージェント定義の修正（コピー元と同じ内容のまま使っている）
- 複数の仕様ファイルをまとめて処理すること
- テストコードの自動生成
- `samples/todo-api.yaml` で見つかった仕様の問題の修正（DELETE だけ認証が不要、エラー応答が定義されていない など）
