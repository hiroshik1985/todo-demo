# Reusable Prompt Files（使い方）

- VS Code の Copilot Chat で **Attach context → Prompt…** を押し、このフォルダの `*.prompt.md` を選ぶだけで実行できます。
- まずは `_global.context.prompt.md` を添付しておくと、Copilot が前提を誤解しにくくなります。

## 推奨順序
1. `_kickoff.prompt.md`（任意）または `setup.bootstrap.prompt.md`（点検/補修）
2. `contracts.prompt.md`
3. `service.todo.prompt.md`
4. `service.label.prompt.md`
5. `bff.gateway.prompt.md`
6. `webapp.prompt.md`
7. `ops.compose.prompt.md`（任意）
8. `guardrails.prompt.md`

## コツ
- 各ステップは **Draft PR / ≤ 5 files / ≤ 500 LOC** を厳守
- ステップ後は `pnpm -r run codegen && pnpm -r test`
- あいまいな点は **最初に1つだけ質問**させる
