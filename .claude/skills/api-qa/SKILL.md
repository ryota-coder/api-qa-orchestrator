---
name: api-qa
description: API仕様ファイルを api-explorer で整理し、その結果を test-designer に渡してテスト観点を出す
argument-hint: <API仕様ファイルのパス>
disable-model-invocation: true
---

API仕様ファイル `$ARGUMENTS` について、次の2ステップを順番に実行してください。

## ステップ1: 仕様の整理（api-explorer）

api-explorer サブエージェントを呼び出し、`$ARGUMENTS` のAPI仕様を整理させてください。

## ステップ2: テスト観点の整理（test-designer）

test-designer サブエージェントを呼び出し、ステップ1で得た整理結果をテキストとしてそのまま渡して、テスト観点を整理させてください。

## 最終出力

次の2つを、この順番でチャットに出力してください。

1. `## 1. API仕様の整理`：ステップ1の結果
2. `## 2. テスト観点`：ステップ2の結果

## ルール

- `$ARGUMENTS` が空の場合は、何も実行せず「API仕様ファイルのパスを指定してください（例: /api-qa samples/todo-api.yaml）」と返す
- サブエージェントの結果を要約・加工せず、そのまま出力する
- ファイルの作成・編集はしない
