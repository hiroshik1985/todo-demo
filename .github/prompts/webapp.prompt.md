# フロント: web-portal（Next.js + Tailwind + shadcn/ui）
## 目的
shadcn/ui を標準UIとして導入し、一覧/作成フォームを最小で実装。

## タスク
- Next.js アプリを `frontend/apps/web-portal` に作成（未作成なら）し、**Tailwind** を有効化
  - devDeps: tailwindcss, postcss, autoprefixer, tailwindcss-animate
  - `postcss.config.js` / `tailwind.config.ts` を生成し、`content` に `app/**/*`, `components/**/*`, `src/**/*` を含める
  - `globals.css` に `@tailwind base; @tailwind components; @tailwind utilities;` と shadcn の CSS 変数をセット
- **shadcn/ui を初期化**
  - ルートを `src/components` とし、`npx shadcn@latest init -d` を実行する前提の設定・ファイルを追加
  - 必要パッケージ: class-variance-authority, lucide-react, @radix-ui/react-slot
- **shadcn コンポーネントを追加（最低限）**
  - `button`, `input`, `label`, `select`, `badge`, `card`, `table`, `checkbox`, `dialog`, `toast`, `popover`, `command`, `skeleton`, `separator`, `form`
  - コマンド（README に追記）: `npx shadcn@latest add <name>`
- フォームは **react-hook-form + zod** で実装（依存を追加）
- 画面要件（1ページでOK）
  - **一覧**: タスク（title / done / labels）をテーブルで表示（`card` + `table`）
  - **ラベル作成**: `dialog` 内に `input` ＋ `button`
  - **ToDo作成**: `input(title)` + **複数ラベル選択**（`popover` + `command` + `checkbox` でマルチセレクト）＋ `button`
  - **完了切替**: 行ごとに `checkbox` で done を切替
  - フィードバック: 成功/失敗に `toast` を使用
- GraphQL 呼び出し
  - エンドポイント: `process.env.NEXT_PUBLIC_GRAPHQL_ENDPOINT`（`.env.local` にセット）
  - フロント用の型は `frontend/packages/graphql-client` の codegen 出力を利用
- アクセシビリティ/デザイン
  - ボタン等に `aria-*` を適切に付与、キーボード操作を保証
  - テーマは shadcn のデフォルト（変数ベース）。独自色の指定はしない
- **Draft PR: web-portal** を作成（≤ 5 files / ≤ 500 LOC）
