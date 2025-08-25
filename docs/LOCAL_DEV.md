# ローカル開発ガイド

本プロジェクトは「フロント/バック分離 + BFF(GraphQL) + プラットフォーム=モジュラモノリス + gRPCサービス（todo/label）」の最小構成です。  
ローカルでは **in-memory** で動作し、DBやAWSは不要です。

## ポート割り当て（目安）
- **web-portal**（Next.js）: `http://localhost:3000`
- **gateway-bff**（GraphQL）: `http://localhost:4000/graphql`
- **todo-service**（gRPC）: `localhost:50051`
- **label-service**（gRPC）: `localhost:50052`

## 環境変数（サンプル）
### backend/bff/gateway-bff/.env.local
```
PORT=4000
TODO_GRPC_URL=localhost:50051
LABEL_GRPC_URL=localhost:50052
NODE_ENV=development
LOG_LEVEL=debug
```

### backend/services/todo-service/.env.local
```
PORT=50051
```

### backend/services/label-service/.env.local
```
PORT=50052
```

### frontend/apps/web-portal/.env.local
```
NEXT_PUBLIC_GRAPHQL_ENDPOINT=http://localhost:4000/graphql
```

## 最短手順
```bash
pnpm i
pnpm -r run codegen
# 別ターミナルで順に:
pnpm --filter ./backend/services/label-service start:dev
pnpm --filter ./backend/services/todo-service start:dev
pnpm --filter ./backend/bff/gateway-bff start:dev
pnpm --filter ./frontend/apps/web-portal dev -p 3000
```

> `start:dev`/`dev` スクリプトが未定義なら、Copilot に「package.json に開発コマンドを追加して」と依頼してください。

## Docker Compose（一括起動・任意）
`infra/dev/docker-compose.yml` は `ops.compose.prompt.md` で Copilot に生成させます。
