---
paths:
  - '.github/**'
  - 'package.json'
  - 'package-lock.json'
  - 'firebase.json'
---

# デプロイ・CI・依存の注意

## Firebase Hostingデプロイ手順

**デプロイは GitHub Actions だけで行う。ローカルからはデプロイしない**（firebase-tools はローカルに入れない）。
`main` への push で GitHub Actions が自動デプロイする（`.github/workflows/deploy.yml`）。すぐ出し直したいときは Actions の画面から手動で実行する（`gh workflow run deploy.yml`）。
PR では `.github/workflows/ci.yml` が、下の 2 つのジョブと同じ確かめをデプロイなしで流す（`verify` = deploy ジョブの Lint〜Build、`browser-tests` = ブラウザテスト）。
ジョブは2つで、並列に走る。

| ジョブ          | 内容                                                     | デプロイを止めるか |
| --------------- | -------------------------------------------------------- | ------------------ |
| `deploy`        | lint → 型チェック → `npm test` → build → Firebase deploy | **止める**         |
| `browser-tests` | Chromium 用意 → `npm run test:browser`                   | 止めない           |

**`browser-tests` は意図的に `needs` で繋いでいない。** 理由は2つ:

1. Chromium のダウンロードと apt を挟むので、外的要因で失敗しうる経路が増える。
   **防災アプリの公開が、UIテストの環境差やネットワークの不調で止まるのは本末転倒**
2. ブラウザテストが守っているのはフォーカス・ARIA・マーカーの実寸といったUIの質で、
   スコア計算や気象庁データのパースではない。後者は `deploy` 側の `npm test` が守る

失敗すればコミットに赤いチェックが付くので気づける。Linux ランナーでの挙動が十分に
安定したと判断できたら `deploy` に `needs: browser-tests` を足してゲートに昇格させる。

- **`npm ci` に `--omit=dev` を付けないこと。** `adapter-static`・`svelte`・`vite` はすべて
  `devDependencies` にあり、ビルドに必要。`dependencies` は実際にバンドルされる
  `leaflet` だけにしている（この分離のおかげで `npm audit --omit=dev` が本番ツリーの
  脆弱性だけを見られる）
- **`npm run verify:jma` はどちらのジョブにも入れないこと。** 実APIを叩くので、
  気象庁側の不調でデプロイが止まる。あれは人が回して結果を見るもの
- Chromium のダウンロードは `~/.cache/ms-playwright` にキャッシュしている
  （`--with-deps` の apt はキャッシュされない）
- **CI のサービスアカウント（`secrets.FIREBASE_SERVICE_ACCOUNT`）には
  `Service Usage ユーザー`（`roles/serviceusage.serviceUsageConsumer`）のロールが要る。**
  firebase-tools 15.34.1 時点で、デプロイ前に Firebase Hosting API の有効状態を
  Service Usage API に問い合わせるようになっており、権限がないと
  `HTTP Error: 403, Permission denied to get service [firebasehosting.googleapis.com]` で落ちる
  （15.28.1 では問い合わせていなかった）。
  サービスアカウントを作り直すときは Hosting 系のロールと合わせて付ける
- **firebase-tools の版は `deploy.yml` で固定している**（`npx firebase-tools@15.36.0`）。
  以前は `@latest` で、新しい版の挙動の変化（上の 403 など）に気づかず切り替わっていた。
  上げるときは版を書き換え、デプロイが通ることを確かめる
- **`deploy` ジョブの Node は 24 に留めている**（`browser-tests` は 26）。firebase-tools が依存する
  `superstatic` が engines で `"20 || 22 || 24"` を要求し、26 だと `npx` が `EBADENGINE` で落ちる。
  superstatic が対応したら揃えて上げる

## TypeScript のバージョン

**TypeScript は 6 系に据え置き。以下が TS 7 に対応したら上げる**（2026-08-14 に一度見送り、
2026-10-28・2026-12-01（TS 7.0.2）時点でも未対応を確認）:

- `@sveltejs/kit` 3.x — peerDependencies が `typescript: ^6.0.0`。`svelte-kit sync` が
  TS の JS API（`ts.readConfigFile` / `ts.parseJsonConfigFileContent`）で tsconfig を検証するため、
  JS API を持たない TS 7（Go ネイティブ版）では落ちる
- `svelte-check` 4.x — peerDependencies が `typescript: ^5.0.0 || ^6.0.0`（内部の `svelte2tsx` は
  0.7.64 で `^7.1.0-0` を受け入れ始めたが、7.0.x は対象外）
- `typescript-eslint` 8.x（`@typescript-eslint/*` 一式）— peerDependencies が `typescript: >=4.8.4 <6.1.0`

確認は `npm view <pkg> peerDependencies`。Dependabot は `typescript` の 6.1 以上を無視する設定にしてある（typescript-eslint の peer が `<6.1.0` のため）
（`.github/dependabot.yml`）。上げるときはそこも外す
