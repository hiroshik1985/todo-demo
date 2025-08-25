# リポ全体のコンテキスト（常時添付用）
## 目的
Copilot がこのリポの前提（アーキ/規約/境界）を常に理解するための共通コンテキスト。

## 前提アーキテクチャ
- フロント: Next.js（web-portal）
- BFF: NestJS GraphQL（gateway-bff：参照集約、DataLoaderでN+1回避、Mutation最小）
- バックエンド（=プラットフォーム）: モジュラモノリス（NestJS, `modules/<name>/{domain,application,infra,api}`）
- 個別MS: NestJS gRPC（todo-service / label-service は in-memory）
- 契約: 外部=GraphQL / 内部=Proto（ts-proto で型生成）

## 境界と依存方向
- UI→BFF: HTTP/GraphQL
- BFF→Service: gRPC（ts-proto生成クライアント）
- Cross-field（例: Todo.labels）: BFFでDataLoaderバッチ
- 依存: `api → application → domain`、`infra` は adapter（domain/application から依存しない）

## ルール
- **Draft PR** 前提、**≤ 5 files / ≤ 500 LOC**（超える場合は分割）
- 契約変更は **additive** のみ。変更後は `pnpm -r run codegen && pnpm -r test`
- あいまいな点があれば **最初に1つだけ質問**してから続行
- UI は **shadcn/ui + Tailwind**、フォームは **react-hook-form + zod**
- ログは `@nestjs/pino`、requestId/traceId を伝搬

## 成果物の期待
- 変更は小さく、各ステップで Draft PR を作成
- コードとテストを同時に追加
