# サービス: todo-service（NestJS gRPC）
## 目的
todo の gRPC サービスを in-memory で実装。

## タスク
- `backend/services/todo-service` を NestJS microservice (Transport.GRPC) で作成
- proto を読み込み、Create/Toggle/Get/List(limit) を実装（Mapで保持）
- ユニットテスト（作成→切替→取得、limit の確認）
- **Draft PR: todo-service**（≤ 5 files / ≤ 500 LOC）
