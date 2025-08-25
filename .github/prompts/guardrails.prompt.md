# ガードレール（PRサイズ・契約破壊）
## 目的
PRが大きすぎる/契約破壊をCIでブロック。

## タスク
- `.github/workflows/pr-guard.yml`:
  - PRが >5 files または >500 LOC なら失敗
  - `package.json`/lock 変更で失敗（依存追加は専用PR）
- メインCIに追加:
  - GraphQL: `graphql-inspector diff --fail-on-breaking`
  - Proto: `buf breaking --against origin/main`
  - `pnpm -r run codegen && pnpm -r test`
- **Draft PR: guardrails** を作成
