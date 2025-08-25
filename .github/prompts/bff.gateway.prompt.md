# BFF: gateway-bff（NestJS GraphQL）
## 目的
GraphQL を公開し、Resolver で gRPC クライアントを呼び分け、Todo.labels を DataLoader で解決。

## タスク
- `backend/bff/gateway-bff` を NestJS GraphQL で作成。`contracts/graphql/schema.graphql` をロード
- todo/label の gRPC クライアントを注入（ts-proto 生成物のラッパを使用）
- Query/Mutation を実装。`Todo.labels` は DataLoader でバッチ解決
- e2e テストを1本（labels 解決を検証）
- **Draft PR: gateway-bff** を作成
