# リポ共通ルール（常時適用）

## アーキテクチャ要約
- フロント → **BFF(GraphQL)** → **プラットフォーム（モジュラモノリス）** / **独立MS(gRPC)**
- UI→BFF は **HTTP/GraphQL**、BFF→サービスは **gRPC**（ts-proto）
- 交差フィールド（例: `Todo.labels`）は BFF で **DataLoader** によりバッチ解決
- 書き込みは原則 BFF の Mutation → gRPC（今回は in-memory）

## ガードレール
- **Draft PR** で進める。**≤ 5 files / ≤ 500 LOC** を厳守（超える場合は分割）
- 契約（GraphQL/Proto）は **additive** のみ。変更後は `pnpm -r run codegen`
- 依存追加は最小限。あいまいな点は **1つだけ質問**してから実装
- CI では `graphql-inspector` / `buf breaking` / `vitest` を実行（`guardrails.prompt.md` で追加）

## 命名
- アプリ: `todo-service`, `label-service`, `gateway-bff`, `web-portal`
- GraphQL: type/input/enum = PascalCase、field = camelCase、enum値 = UPPER_CASE
- Proto: Service/Message = PascalCase、fields = snake_case
- Kubernetes: Deployment `<app>` / Service `<app>-svc`（例: `todo-service-svc`）

## ログ
- `@nestjs/pino` を使用し JSON ログ。`requestId/traceId` を伝搬
- Resolver/Handler 開始・終了・エラーを記録。秘密情報はマスク

## テスト
- フレームワーク: Vitest
- サービス: ユニットテスト（ネットワーク無し）
- BFF: e2e（gRPCはモック）
- コマンド: `pnpm -r run codegen && pnpm -r test`

## UI ルール（shadcn/ui）
- UI は **shadcn/ui + Tailwind** を標準とする。独自色指定は禁止（テーマはCSS変数ベース）
- コンポーネント: button / input / label / select / badge / card / table / checkbox / dialog / toast / popover / command / skeleton / separator / form
- アイコンは **lucide-react**、フォームは **react-hook-form + zod**
- a11y: フォーカスリング・aria属性・キーボード操作を担保
