# ufo-simulator-v2

Pixi.js を使った UFO フライトシミュレータ。物理演算（加速・摩擦・ブースト）+ パーティクル + トレイル + サウンド。GitHub description: 「UFO飛ばすやつ v2」。

## スタック

- TypeScript / Vite
- パッケージマネージャ: Bun（`bun.lock` あり）
- レンダリング: Pixi.js（WebGL）
- Lint: Biome / Husky + lint-staged

## 操作

- 移動: 矢印キー or WASD
- ブースト: スペース（リチャージあり）
- ブースト蓄積: スペース長押し
- 画面リサイズに自動追従

## 開発

```bash
bun install
bun run dev          # Vite
bun run build        # tsc + vite build
bun run lint         # Biome
```

## デプロイ

公開はしていない（GitHub Pages 無効、デプロイ用ワークフローも無い）。ローカルの `bun run dev` で確認する。

## CI

- `.github/workflows/ci.yml`（Biome / 型チェック / ビルド）
- CodeQL: `codeql.yml` / PR レビュー: `gemini-review.yml` / Dependabot patch/minor は `dependabot-automerge.yml` で auto-merge
