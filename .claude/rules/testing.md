---
paths:
  - '**/*.test.ts'
  - 'vitest*.config.ts'
---

# テストの決まり

## テスト方針

テストは3層に分かれており、**設定ファイルごとに実行コマンドが違う**。

| 層               | ファイル            | 設定                       | コマンド               | 外部依存          |
| ---------------- | ------------------- | -------------------------- | ---------------------- | ----------------- |
| ロジック（既定） | `*.test.ts`         | `vitest.config.ts`         | `npm test`             | なし              |
| ブラウザ         | `*.browser.test.ts` | `vitest.browser.config.ts` | `npm run test:browser` | Chromium バイナリ |
| 実API            | `*.live.test.ts`    | `vitest.live.config.ts`    | `npm run verify:jma`   | ネットワーク      |

**下2層は `vitest.config.ts` の `exclude` で `npm test` から外している。** 外部リソースが
無い環境で `npm test` が落ちないようにするため。両方まとめて走らせるなら `npm run test:all`。

- テストファイルは対象ファイルと同じディレクトリに置く
- `vi.mock` はモジュールトップレベルに置く（関数内で呼ぶとhoist問題が起きる）
- モジュールモックの設定は `beforeEach` で `vi.mocked(fn).mockResolvedValue(...)` を使う
- `scoreWeather`, `scoreEarthquake`, `scoreTsunami`, `scoreVolcano`, `scoreAir` は直接テストできるよう `export` している
- APIのパース・マッチングロジックも純関数として `export` してテストする
  （`parseShindo` / `mergeQuakeEntries` / `summarizeByPrefecture` / `levelsFromCodes` /
  `prefCodesForTsunamiArea` / `volcanoLevelFromName` / `filterAlertsByDistance` / `estimateShindo`）
- **テストはネットワークに出ない。** `vi.stubGlobal('fetch', ...)` でモックするか、
  パース関数に直接データを渡す
- 例外は `*.live.test.ts`（気象庁コード表の追随確認）。`vitest.config.ts` の `exclude` で
  通常実行から外し、`npm run verify:jma` でのみ走らせる。
  **実APIを叩くテストは「空振りパス」に注意する** —— 取得失敗で0件になっても
  「未知コードなし」で通ってしまうため、件数が0でないことを先に assert する

### ブラウザモード（`*.browser.test.ts`）

`@vitest/browser` ＋ Playwright（Chromium）＋ `vitest-browser-svelte`。
初回は `npx playwright install chromium` が必要。

**`.svelte` コンポーネントもここではテストする**（node 側は従来どおりロジックのみ）。
ただし**本物のブラウザでしか確かめられないことに限る** —— 起動が重いので、
jsdom でも書けるアサーションを持ち込まない。具体的には:

- `document.activeElement`（フォーカスがどこへ移るか）
- `getComputedStyle` の解決結果（CSSカスタムプロパティの継承・実際の行の高さ・`em` の比率）
- `localStorage` を跨いだ再評価での復元
- Leaflet が実際に生成したマーカーの実寸・重なり順

書くときの注意:

- **`vitest.browser.config.ts` の `compilerOptions.runes` は `vite.config.ts` と揃える。**
  アプリと違うコンパイラ設定でテストしても意味がない
- **`vi.resetModules()` は効かない。** ブラウザのモジュールレジストリが URL 単位で永久に
  キャッシュするため。モジュール初期化の副作用（`pinnedStore` の localStorage 読み込み等）を
  やり直したいときは `import('./mod.ts?evaluation=N')` とクエリを変えて別 URL にする
- **ネットワークに出ないのはブラウザモードでも同じ。** 地図のテストは
  `L.TileLayer.prototype.getTileUrl` を data URI に差し替えてタイル取得を止める。
  `createTile` ごと置き換えると Leaflet 内部の管理が入らず例外になる
- `riskStore` は `vi.mock` で writable に置き換える（自動更新とAPI取得を止める）。
  `pinnedStore` は本物を使う
- ピン押下後のフォーカス確認は `tick()` 1回では足りない —— ハンドラ自身が
  `tick()` を待ってからフォーカスを移すため。数回流す
