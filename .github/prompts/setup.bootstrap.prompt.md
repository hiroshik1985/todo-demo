# セットアップ（モノレポ点検＆不足の補修）
## 目的
既存の骨子を点検し、不足があれば**最小限のみ**補修する（冪等）。

## タスク
- ルート:
  - `pnpm-workspace.yaml` の各グロブを点検。不足があれば追記
  - `package.json` に scripts: `"codegen": "buf generate && graphql-codegen"`, `"test": "vitest run"`
- `.vscode/settings.json`: `chat.promptFiles=true` と `[".github/prompts"]` を確認・修正
- ディレクトリ（存在チェックのみ。なければ作成）:
  - frontend/apps/web-portal, frontend/packages/{ui,graphql-client,config}
  - backend/bff/gateway-bff
  - backend/platform/{apps/platform-api,modules,packages/{common,persistence,messaging,observability,testing},migrations}
  - backend/services/{todo-service,label-service}
  - backend/packages/grpc-clients
  - contracts/{graphql,proto}
  - shared/{sdk,config,eslint-config,tsconfig}
- CI 骨子（存在しなければ）:
  - `.github/workflows/ci.yml` → install → codegen → test
- **Draft PR: workspace-bootstrap** を作成（≤ 5 files / ≤ 500 LOC）

## 出力
- 追加/修正ファイルの一覧
- Draft PR リンク
