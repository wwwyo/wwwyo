# wwwyo.dev

個人の portfolio / blog サイト。成果物の一覧と、個人の日記を置く。

## 設計原則

- **blog は個人の日記**: 人に読ませるための記事ではなく、自分の記録として書く。静的テキストだけの記事でよい。MDX なので interactive なコンポーネント（tools の埋め込み・外部 API を叩くデモ等）も埋め込めるが、それは副産物で、置く条件ではない（2026-11 に「interactive 記事だけを置く」方針を廃止した）
- **tools の埋め込みは iframe**: [wwwyo/tools](https://github.com/wwwyo/tools) のコードを import しない
- **デフォルト zero-JS**: 記事本文は静的 HTML。ブラウザで動かすコンポーネントだけ `client:visible` を付ける
- **個人プロジェクトは `/projects` に置く**: 進行中・停止済み・ハッカソン作品を問わず、個人プロジェクトを静的な一覧 + 詳細ページとして置く。旧 path `/hobby` は「趣味」と読めて実態（進行中のプロダクト・受賞作）より軽く見えるため 2026-10 に改名し、`public/_redirects` で 301 している
- **README は置かない**: GitHub の repo home はファイル一覧のままにし、README 本文を表示させない。入口・セットアップ手順の正本は `AGENTS.md`。`.github/workflows/ci.yml` が root の `README*`（大文字小文字を問わない）を検出して fail する

## ディレクトリ構造

```
wwwyo.dev/
├── src/
│   ├── content/
│   │   └── blog/
│   │       ├── hello-world.mdx              # island を持たない記事は単体ファイル
│   │       └── why-hdr-looks-brighter/      # island を持つ記事はフォルダ
│   │           ├── index.mdx
│   │           └── _components/             # この記事専用の island（collocation）
│   ├── components/      # 複数ページで共有するコンポーネント
│   └── pages/
├── mise.toml
└── cloudflare.config.ts # Cloudflare Workers static assets（cf で deploy）
```

- **記事専用の island は記事と同じ場所に置く（collocation）**: 1記事でしか使わない island は `src/content/blog/<slug>/_components/` に置き、MDX から `./_components/Foo` で相対 import する。記事の追加・削除がフォルダ単位で完結する。複数記事で共有するものだけ `src/components/` に置く
- **island を持つ記事は `<slug>/index.mdx`**: glob loader は `<slug>/index.mdx` の id を `<slug>` に畳むため、URL は `/blog/<slug>/` のまま保たれる。`<slug>/<slug>.mdx` にすると id が `<slug>/<slug>` になり URL が変わるので使わない
- **`_components/` の `_` prefix は「コンテンツではない」印**: content collection の loader は `**/*.mdx` しか拾わないので `.tsx` が entry に混ざることはないが、Astro の慣習に合わせて underscore を付けている

## 情報設計

- **blog URL**: `/blog/[slug]/`。slug はファイル名で日付は入れない（URL は短く保つ）。一覧はトップページ（`/`）。タグ・ページネーションは記事が増えるまで作らない
- **blog frontmatter**: `title` / `description` / `pubDate`（+ 必要になったら `updatedDate`）
- **RSS**: `/rss.xml` を `@astrojs/rss` で配信している
- **OGP**: 当面はサイト共通の静的画像1枚。記事別 OGP は wwwyo/tools の satori + `@resvg/resvg-js` ビルド時静的生成の知見を流用して、記事が増えてから導入
- **projects**: `/projects` に個人プロジェクトを期間の新しい順で一覧表示し、各プロジェクトは `/projects/[slug]/` の詳細ページ（画像・動画・外部リンク）へリンクする。データは `src/data/projects.ts` に集約し、配列の順序がそのまま一覧の表示順になる。サムネイル・画像は `src/assets/projects/` に置いて import する
- **外部リンクの OGP カードはスナップショットから作る**: `externalUrl` のカードは `src/data/ogp.json` + `src/assets/ogp/` を読む。`externalUrl` を追加・変更したら `bun run ogp:update` を回す（回し忘れると build が失敗する）。build 時に外部サイトを fetch しない — 取得元の rate limit で画像が黙って欠けるため（理由は `tools/update-ogp.mjs`）
- **リンクは人間が読めるページにする**: 読者に出す URL はブラウザで開いて意味のある応答が返るものに限る。API エンドポイント（POST 専用で GET すると 405 JSON を返す等）は docs のページ URL に差し替える
- **リンクはページ冒頭に置く**: 詳細ページの外部リンク・受賞などの重要情報はヘッダー直下（メディア・本文より上）に書く。読者は最後まで読まない前提でレイアウトする

## セットアップ

ツールは mise で管理している。

```bash
mise install   # mise.toml に従ってツールをインストール
bun install
bun run dev    # 開発サーバー
bun run deploy # ビルド + Cloudflare Workers へ deploy
```

- **main への merge = 即 deploy**: `.github/workflows/deploy.yml` が main push で `bun run deploy` を実行する。merge はそのまま本番公開なので、merge 前の確認（規約・クレジット表記などの公開条件）が実質の公開ゲート

## 運用

- **本番への write は明示承認を得てから実行する**: Cloudflare zone 設定（`cf` CLI の write 操作）など repo の外に効く本番変更は、提案と実行を分ける。「指示があれば実行します」と保留した変更を、承認の無いまま次の turn で適用しない
- **SEO・インデックス調査**: `.agents/skills/seo/` を参照（session-consolidate が維持）
- **`.hallmark/preflight.json` の `sources` に載っているファイルを変えたら `bun run preflight:update`**: CI が `bun run preflight:check` で hash の drift を落とす。対象は設計ソースだけで、`package.json` は含めない（理由は `tools/preflight.mjs`）

## 技術スタック

- Bun
- Astro + MDX + React（`@astrojs/react`。island は `client:visible` を基本にする）
- **island の描画確認は agent-browser**: Orca 内蔵ブラウザでは IntersectionObserver 依存の `client:visible` island の hydration が観測できない（scroll しても screenshot が空白のまま）。island の見た目の検証は Orca 優先の例外として agent-browser に fallback する
- リセットは uaplus.css をベンダリングして使う（Tailwind は 2026-07 に外した。utility class を使わず、preflight が記事本文の margin を消していたため。wwwyo/tools は Tailwind のままで、blog とはデザインの方針が別なので揃えない）
- **ICC プロファイルが本体の画像は `public/` から配る**: HDR 記事の `public/hdr/` の画像は Astro の画像最適化を通すと壊れる。`src/assets/` へ移さない
- **等幅フォントを総称 `monospace` 単独で指定しない**: 日本語ロケールの Chromium は総称 `monospace` を Osaka-Mono に解決するが、Osaka の実体が無い macOS ではフォールバックも効かず ASCII まで豆腐になる（2026-10 に skillctrl のサムネイル SVG と詳細ページで発生）。CSS は `var(--font-mono)` / `var(--sc-font-mono)`、SVG の `font-family` は Menlo を含む実フォント列を書く。CI の `bun run check:font-stack` が検出する（理由と却下案は `tools/check-font-stack.mjs`）
- Cloudflare Workers static assets（`cf` で deploy、custom domain: wwwyo.dev）
  - **build・deploy は `cf`**: `@astrojs/cloudflare` adapter（15 系 beta）が `astro build` の出力を `.cloudflare/output/v1/`（Build Output）に書き、`bun run deploy`（`cf build && cf deploy --prebuilt --mode production`）がそれを送る。Worker の設定は `cloudflare.config.ts`。dev は従来どおり `bun run dev`（`astro dev`）。adapter 15・`cf`・`@cloudflare/vite-plugin` 2.0 は beta なので、これらを上げる PR は CI の `cf deploy --dry-run` が通ってから merge する
  - **全ページ prerender の静的サイトのまま保つ**: adapter には `imageService: "compile"` と `session: false` を渡し、既定で足される `IMAGES`・`SESSION`（KV）binding を止めている。binding が増えると deploy token に KV・Images の権限が要り、未作成の KV を auto-provision しようとする。CI の `cf deploy --dry-run` の出力で binding が `env.ASSETS` だけかを確認できる
  - `public/_redirects` はローカルの `astro dev` では解釈されない（本番の Workers static assets が解釈する）

## CSP（Content Security Policy）

- **CSP は Astro の `security.csp` で管理する**（`astro.config.mjs`）。island hydration 等の inline script の hash 入り meta CSP をビルド時にページごとに生成する。`public/_headers` の CSP には meta で指定できない `frame-ancestors` だけを置く（両方に directive を書くと積集合で評価されるため、script-src 等を header 側に足さないこと）
- **記事・コンポーネントで `style=""` 属性を使わない**: style-src に hash が含まれるため `'unsafe-inline'` はブラウザに無視される。装飾は CSS クラス（`global.css`）で行う。JS からの `element.style` 操作は CSP の対象外なので island 内の React は問題ない

## パッケージ管理

- exact ピン留め（`bunfig.toml` の `exact = true`）
- mise の tool 追加は `mise use --pin --before 7d <tool>@latest`（supply-chain cooldown 7day）

## Pullfrog

設定の正本は [`.github/pullfrog.config.sh`](.github/pullfrog.config.sh)。初回レビューは自動、追加コミットの再レビューは無効。追加レビューは必要時に `@pullfrog` で依頼する。
