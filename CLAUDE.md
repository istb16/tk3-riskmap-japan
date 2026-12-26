# 日本リアルタイム危険マップ — CLAUDE.md

## プロジェクト概要

日本全国の気象・地震・大気汚染データをリアルタイムに統合し、
地域ごとの危険スコア（0〜100）をランキングと地図で可視化するSPA。

分野ごとの決まりは `.claude/rules/` に分けてあり、該当するファイルを触るときに読み込まれる。
設計を変えるときは、触る前でも該当するものを読む。

| ファイル     | 内容                                                          |
| ------------ | ------------------------------------------------------------- |
| `regions.md` | 対象64地域の境界・表示名・読み・震度の照合                    |
| `scoring.md` | スコアの意味・設計原則・配点と段階表・地震の時間減衰          |
| `jma-api.md` | 使用APIの一覧とAPI選定の注意点・`verify:jma`                  |
| `pinning.md` | ピン留めの保存の契約とUIで外してはいけない点                  |
| `testing.md` | テストの3層・ブラウザモードの注意                             |
| `deploy.md`  | デプロイとCIのジョブ・firebase-tools・TypeScript のバージョン |
| `ui.md`      | カラーパレット・OGP 画像・ビルド情報の表示                    |

## 開発コマンド

```bash
npm run dev           # 開発サーバー起動（localhost:5173）
npm run build         # 本番ビルド → build/ フォルダ
npm run preview       # ビルド結果のプレビュー
npm run check         # TypeScript型チェック
npm test              # ロジックのテスト（vitest run・外部依存なし）
npm run test:watch    # ウォッチモードでテスト
npm run test:coverage # カバレッジレポート生成
npm run test:browser  # ブラウザモードのテスト（Chromium が必要）
npm run test:all      # npm test ＋ test:browser
npm run verify:jma    # 気象庁コード表の追随確認（実APIにアクセス）
npm run lint          # ESLint ＋ Prettier のチェック
npm run lint:fix      # ESLint --fix ＋ Prettier --write
npm run format        # Prettier --write
```

**改行コードは LF に固定している（`.gitattributes` の `* text=auto eol=lf`）。**
これを外すと Windows では `core.autocrlf=true` が作業ツリーを CRLF でチェックアウトし、
Prettier の既定（`endOfLine: "lf"`）と食い違って **`npm run lint` が内容は同一のまま失敗する**。
`.prettierrc` に `endOfLine: "auto"` を足して両方許す対処に切り替えないこと ——
開発機ごとに改行が変わる状態が残る。
`.gitattributes` を変更した直後は `git add --renormalize .` でインデックスを揃える。

## 設計変更時の必須手順（grill-me）

**スコアリング・データソース・アーキテクチャに影響する変更は、実装前に `/grill-me` を実行すること。**
これは任意ではなく必須。ユーザーの指示が具体的な数値を含んでいても省略しない
（数値は決まっていても、その数値が既存ロジックと衝突するかどうかは grill で初めて見える）。

### 必須とする理由

このプロジェクトのスコアは**閾値の集合**でできている。値だけをコードに残しても
「なぜその値なのか」「何を検討して捨てたのか」が失われ、後から誰も安全に変更できなくなる。
実際に、grill を通したことで以下が実装前に判明した:

- 警報スコアを 40/70 に上げると従来の単純加算では悪天候時に全都道府県が100へ張り付き、
  ランキングとして機能しなくなる → カテゴリ内max の設計に至った
- 震度ベースにすると既存の距離減衰が二重減衰になる
- 熱中症の入力を体感温度に差し替えるなら閾値も一緒に較正しないと壊れる

### 記録の書き方

- 出力先は `.grill/<kebab-case-topic>.md`
- **書くタイミングは「実装に着手できる状態になった時点」**（実装完了時ではない）
- 構成は grill-me スキルの雛形に従う
  （Intent / Constraints / Key decisions / Surfaced assumptions / Open questions / Out of scope）。
  空になったセクションは削除する。`TBD` は残さない
- **Key decisions は「決定・理由・却下した代替案」の3点セットで書く。** 却下案を書けないなら
  まだ選択していない
- **検証済みの事実と推測を区別する。** 「実データで確認した」「推測」を明示的に書き分ける
- 閾値を変えたときは、較正に使った実データの分布（中央値・最大・件数）を残す
- 実装中に前提が崩れたら記録を更新する。コミット前に最新化すること

既存の記録:

- [`.grill/risk-scoring-redesign.md`](.grill/risk-scoring-redesign.md)
  （危険スコアの震度ベース化・生命危険度への基準統一・カテゴリ内max・地域粒度の見直し）
- [`.grill/map-marker-size-by-risk.md`](.grill/map-marker-size-by-risk.md)
  （地図マーカーのサイズを危険度別に変える）
- [`.grill/region-filter-suggest.md`](.grill/region-filter-suggest.md)
  （地域フィルタ。かな照合・全国順位の維持・地図も絞る・入力欄をパネルの外に置く）
- [`.grill/pin-favorite-regions.md`](.grill/pin-favorite-regions.md)
  （地域のピン留め。危険度で行の密度を変える・重複表示・localStorage の契約）
- [`.grill/jma-warning-r8-migration.md`](.grill/jma-warning-r8-migration.md)
  （警報取得を全国一括 `r8/map.json` へ移行。per-office 凍結の実測・フォールバック非採用・
  雨の残存減衰を作らない判断）
- [`.grill/jma-warning-without-open-meteo.md`](.grill/jma-warning-without-open-meteo.md)
  （Open-Meteo を取得できないときも気象庁の警報を採点する）

## TypeScript 型規約

- **`any` 禁止** — 型安全性を維持するため `any` は使用しない
- **APIレスポンス型を必ず定義する** — `res.json()` の結果は必ず `as ResponseType` でキャストする。レスポンス型インターフェースは各 API ファイル内にローカル定義する（外部から使わないため export しない）
- **外部ライブラリの型を活用する** — Leaflet は `@types/leaflet` から `Map`, `Marker` 等を import して使う。動的 import のパラメータ型は `typeof import('leaflet')` 形式を使う
- **Null の型ガード** — `null` になりうる変数を関数に渡す前に早期 return でナローイングする
- **`strict: true`** — `tsconfig.json` で有効化済み。型チェックは `npm run check` で確認する
- **`src/lib` は `#lib/...` で import し、拡張子まで書く**（`'#lib/regions.ts'`）。SvelteKit 3 で
  `$lib` は廃止され、`package.json` の `imports`（subpath imports）に置き換わった。
  拡張子を省くと TypeScript が解決できない（subpath imports には拡張子補完が効かない）。
  `tsconfig.json` は `svelte-kit sync` が生成する `$app/tsconfig`（`node_modules/$app/tsconfig.json`）を継承する

## 重要な設計制約

- **Firebase Functions禁止** — バックエンドなし、完全フロントエンド構成
- **SSR禁止** — `ssr=false`, `prerender=true` を必須とする
- **有料API禁止** — すべてのデータソースは無料プランで動作
- **APIキー不要** — 使用するすべてのAPIはキーなしでアクセスできる（Open-Meteo・USGS）

## Svelte 5 Runes について

このプロジェクトは Svelte 5 の Runes モードで動作する。

- `$state()`, `$derived()`, `$effect()`, `$props()` を使用
- 旧 `$:` リアクティブ宣言は使用しない
- イベントハンドラは `onclick={}` 形式（`on:click` ではない）

## コミット時の制限

- コミットログは日本語とする
- Co-Authored-By は記載しない
- **`main` には直接 push できない（保護されていて PR が必須）。** 作業ブランチを切って PR を出し、
  CI（`verify`）が通ってからマージする。マージで `main` に入ると
  `.github/workflows/deploy.yml` が自動デプロイする
- **コミットのたびに `package.json` の `version` をパッチ 0.0.1 加算する**
  （`0.1.0` → `0.1.1` → `0.1.2`）。バージョンを含めてステージし、1つのコミットにする。
  **理由: このバージョンはヘッダーに表示され、どのデプロイが公開されているかの判別に使う。**
  据え置くと連続デプロイで表示が変わらず、判別できなくなる（`.claude/rules/ui.md` の「ビルド情報の表示」参照）
