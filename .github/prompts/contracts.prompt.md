# 契約（GraphQL/Proto）とコード生成
## 目的
外部=GraphQL、内部=gRPC の契約を用意し、型生成を通す。

## タスク
- `contracts/graphql/schema.graphql` に ToDo/Label の型・Query/Mutation を定義
- `contracts/graphql/codegen.yml` で生成先:
  - frontend/packages/graphql-client（フロント用hooks/型）
  - backend/bff/gateway-bff（Resolver用型）
- `contracts/proto/{buf.yaml,buf.gen.yaml}` と `todo/*.proto` / `label/*.proto`
  - Todo: Create/Toggle/Get/List(limit)
  - Label: Create/List/Get
- `pnpm -r run codegen` を通す。生成物は各指定先に配置。
- **Draft PR: contracts+codegen** を作成。
