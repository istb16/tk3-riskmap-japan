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
- **Chromium を入れる手順は `.github/actions/install-chromium` にまとめ、`ci.yml` と `deploy.yml` の両方から使う。**
  `--with-deps` の `apt-get update` は、ランナーに初めから登録されている `packages.microsoft.com` が
  落ちるだけで失敗する（2026-12-21 に 403 で発生）。Chromium の依存には要らないので、先に登録を外す。
  Ubuntu のミラーなどの一時的な障害には、1 回だけやり直して備える
- **CI のサービスアカウント（`secrets.FIREBASE_SERVICE_ACCOUNT`）には
  `Service Usage ユーザー`（`roles/serviceusage.serviceUsageConsumer`）のロールが要る。**
  firebase-tools 15.34.1 時点で、デプロイ前に Firebase Hosting API の有効状態を
  Service Usage API に問い合わせるようになっており、権限がないと
  `HTTP Error: 403, Permission denied to get service [firebasehosting.googleapis.com]` で落ちる
  （15.28.1 では問い合わせていなかった）。
  サービスアカウントを作り直すときは Hosting 系のロールと合わせて付ける
- **firebase-tools の版は `deploy.yml` で固定している**（`npx firebase-tools@16.0.1`）。
  以前は `@latest` で、新しい版の挙動の変化（上の 403 など）に気づかず切り替わっていた。
  上げるときは版を書き換え、デプロイが通ることを確かめる
- **Node はどのジョブも 26。** `.npmrc` の `engine-strict=true` が `npx` にも効くので、firebase-tools は
  Node 26 に対応した 16 以降を使う（15 系は依存の `superstatic` が 26 に未対応で、`EBADENGINE` で落ちる）

## TypeScript のバージョン

**型の確かめ（`npm run check`）は TypeScript 7.1 で行う**（`svelte-check --tsgo`）。`typescript-eslint` 8.x が
`typescript <6.1.0` しか受け付けないため、`typescript` は 6.0 系を残し、7 系は `@typescript/native` という別名で
並べて入れている。`.svelte` は `@sveltejs/ts-content-mapper` が読む（`tsconfig.json` の `contentMappers`）。

`typescript-eslint` の peerDependencies が 7 系を含んだら（`npm view typescript-eslint peerDependencies`）、
`typescript` を 7 系に上げ、`@typescript/native` と `--tsgo` と、`.github/dependabot.yml` の `typescript` の除外を外す
