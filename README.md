# AIコーディング実演用：ToDo × Label マイクロサービス雛形（日本語）

**目的**: VS Code の **Copilot（GPT-5 / Claude）** だけで、ToDo×Label の最小アプリを段階的に生成できることを実演します。  
このリポには **プロンプトファイル** と **共通ルール** が同梱済みです。クローン後は Copilot の画面から選ぶだけで進められます。

---

## 必要要件
- VS Code + GitHub Copilot Chat（GPT-5 / Claude 等）
- Node.js 20+ / pnpm 9+

## 最短の流れ
1. VS Code でこのリポを開く → 左の **Copilot Chat** を開く  
2. チャット欄の **クリップ（Attach context）→ Prompt…** → `.github/prompts/` から選択  
3. 次の順番で実行します（**setup はスキップ可**。このリポに骨子はあります）  
   1) `contracts.prompt.md`  
   2) `service.todo.prompt.md`  
   3) `service.label.prompt.md`  
   4) `bff.gateway.prompt.md`  
   5) `webapp.prompt.md`（UIは **shadcn/ui** を標準）  
   6) `ops.compose.prompt.md`（任意）  
   7) `guardrails.prompt.md`  
4. 各ステップのあとにローカルで以下を実行：
   ```bash
   pnpm -r run codegen
   pnpm -r test
   ```

## ローカル起動（目安）
- Web: http://localhost:3000  
- GraphQL (BFF): http://localhost:4000/graphql  
詳細は **docs/LOCAL_DEV.md** を参照してください。

## アーキテクチャ（要約）
- フロント → **BFF(GraphQL)** → **プラットフォーム（モジュラモノリス）** / **独立MS(gRPC)**  
- 参照集約は BFF、交差フィールド（`Todo.labels`）は **DataLoader** でバッチ解決  
- 内部通信は **gRPC（Proto + ts-proto）**、外部公開は **GraphQL**

## ガードレール（共通ルール）
- **Draft PR** / **≤ 5 files / ≤ 500 LOC**（超える場合は分割）
- 契約変更（GraphQL/Proto）は **additive** のみ
- 変更後は `pnpm -r run codegen && pnpm -r test`
- UI は **shadcn/ui + Tailwind** を標準（独自色指定はしない）

---

## うまくいかない時
- プロンプトが見えない → VS Code を **Reload Window**。`.vscode/settings.json` の `chat.promptFiles` を確認
- 依存不足やビルド失敗 → 失敗ログを Copilot に貼り「不足分を追加して」と依頼
- PRが大きい → 「**5ファイル/500行に分割して**」と依頼

> 指示書全文は `COPILOT_HANDOFF_JP.md` にもあります。
