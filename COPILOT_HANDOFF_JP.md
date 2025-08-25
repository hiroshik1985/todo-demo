# Copilot ハンドオフ（日本語・このブロックを貼って開始）

あなたはシニア開発エージェントです。  
このリポの **プロンプトファイル** と **共通ルール** を使って、ToDo×Label の最小アプリを **Draft PRの小さな変更**で段階的に実装してください。  
不明点があれば **最初に1つだけ質問**してから続けてください。

## ゴール
- フロント: Next.js（web-portal）
- BFF: NestJS GraphQL（gateway-bff：参照集約、DataLoaderでN+1回避、Mutation最小）
- プラットフォーム: モジュラモノリス（NestJS, modules の箱だけ）
- 個別MS: NestJS gRPC（todo-service / label-service は in-memory）
- 契約: GraphQL（外部）/ Proto（内部）を単一の真実源として codegen
- ローカル実行: .env.local と（任意で）docker-compose 一括起動
- CIガード: PRサイズ（≤5 files / ≤500 LOC）、契約破壊チェック

## 常時前提
- UI→BFF: **HTTP/GraphQL**、BFF→サービス: **gRPC**（ts-proto）
- 交差フィールド（Todo.labels）は BFFで **DataLoader** バッチ解決
- 書き込みは BFF の Mutation → gRPC（今回は in-memory）
- 命名: `todo-service`, `label-service`, `gateway-bff`, `web-portal`

## 実行手順
> 以降は **Copilot Chat → クリップ（Attach context）→ Prompt…** から `.github/prompts/*.prompt.md` を選ぶだけです。

1) `contracts.prompt.md`  
2) `service.todo.prompt.md`  
3) `service.label.prompt.md`  
4) `bff.gateway.prompt.md`  
5) `webapp.prompt.md`（UIは **shadcn/ui**）  
6) `ops.compose.prompt.md`（任意）  
7) `guardrails.prompt.md`  

各ステップ後に実行:
```bash
pnpm -r run codegen
pnpm -r test
```

## 受入基準（AC）
- GraphQL: `createLabel`→`labels` 反映、`createTodo(title,labelIds)`→`todos(limit)` 取得、`Todo.labels` 解決
- gRPC: Todo/Label の CRUD RPC が in-memory で動作、`ListTodos(limit)` が上限遵守
- UI: ラベル→ToDo作成→一覧でラベル表示
- テスト: サービスに unit ≥1、BFFに e2e ≥1
- ルール: Draft PR / ≤5 files / ≤500 LOC / 契約は additive / `pnpm -r run codegen && pnpm -r test` 実行
