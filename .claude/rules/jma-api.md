---
paths:
  - 'src/lib/api/**'
  - '**/*.live.test.ts'
  - 'vitest.live.config.ts'
---

# 使用APIと気象庁データの注意

## 使用API（すべて無料・APIキー不要・フロント直接fetch）

| API                    | エンドポイント                                             | 用途                                  |
| ---------------------- | ---------------------------------------------------------- | ------------------------------------- |
| Open-Meteo             | `api.open-meteo.com/v1/forecast`                           | 気象（64地点を1リクエスト）           |
| Open-Meteo Air Quality | `air-quality-api.open-meteo.com/v1/air-quality`            | PM2.5・AQI（64地点を1リクエスト）     |
| 気象庁 警報・注意報    | `jma.go.jp/bosai/warning/data/r8/map.json`                 | 警報レベル（全国分を1リクエスト）     |
| 気象庁 地域名          | `jma.go.jp/bosai/common/const/area.json`                   | 区域コード → 名称・市区町村展開       |
| 気象庁 地震情報        | `jma.go.jp/bosai/quake/data/list.json`                     | **都道府県別の実測震度**              |
| 気象庁 津波            | `jma.go.jp/bosai/tsunami/data/list.json` ＋ 詳細JSON       | 津波予報区ごとの警報レベル            |
| 気象庁 噴火警報        | `jma.go.jp/bosai/volcano/data/warning.json`                | 噴火警戒レベル                        |
| 気象庁 早期注意情報    | `jma.go.jp/bosai/probability/data/probability/r8/map.json` | 警報級の可能性（全国分を1リクエスト） |
| 気象庁 火山一覧        | `jma.go.jp/bosai/volcano/const/volcano_list.json`          | 火山コード → 緯度経度（距離判定）     |
| USGS FDSN              | `earthquake.usgs.gov/fdsnws/event/1/query`                 | 地震のフォールバック（推定震度）      |

### API選定の注意点

- **`www.jma.go.jp/bosai/*` は `Access-Control-Allow-Origin: *` を返すのでブラウザから直接叩ける。**
  一方 `data.jma.go.jp/developer/xml/feed/*.xml`（防災情報XMLフィード）は **CORSヘッダを返さない**。
  バックエンド禁止の制約下では使用不可なので、bosai系JSONだけで完結させる。
- **`quake/data/list.json` は約30日分を含む**ため、7日でのフィルタはこちら側で行う。
  また同一地震（`eid`）に複数の報が並ぶので、`eid` 単位でマージしないと重複カウントになる。
- **Open-Meteo の `snow_depth` は m 単位、`snowfall` は cm 単位**。取り違えると100倍ずれる。
- **噴火警報は都道府県コードだけで割り当ててはいけない。** 東京都には約1000km南の
  西之島・硫黄島が含まれるため、無人島の噴火だけで東京が常に全国1位になる。
  `volcano_list.json` の座標で代表地点から200km以内に絞り込む。
- **コード表は公式の配布物を使う。CORS制約は実行時fetchにしか効かない。**
  警報コード・津波予報区・火山警戒レベルの対応表は
  <https://xml.kishou.go.jp/tec_material.html>（気象庁防災情報XMLフォーマット 技術資料）で
  公開されている。`bosai` 系以外はブラウザから叩けないが、**これらは実行時に取得するデータでは
  なくソースに焼き込む静的データ**なので制約を受けない。推測で表を書かず必ず公式表から起こす。
  - 警報コード → 名称: 「コード管理表一式」`jmaxml_*_code.xlsx` の
    「警報等情報要素コード管理表」シート（`code.WeatherWarning`）
  - 津波予報区 / 火山警戒レベル / 火山名: 「個別コード表」`jmaxml_*_Code.zip` 内
    `地震火山関連コード表.xls` のシート31 / 81 / 82
- **津波予報区 → 地域は公式表の「結合表現」行から起こす。**
  例: `785 熊本県 = 構成する津波予報区 712,740`。予報区名で照合すると
  「有明・八代海」「東京湾内湾」のように都道府県名を含まない予報区を取りこぼし、
  かつ複数県にまたがる予報区を1県にしか割り当てられない。
  結果は `Region.tsunamiAreaCodes` に持たせている。
- **警報は per-office の `warning/data/warning/{officeCode}.json` を使わない。**
  2026年5月下旬に更新が止まり、5月の注意報が「発表」のまま凍結している
  （関東6都県すべて Last-Modified が5月下旬で凍結、その間に発令された千葉の
  土砂災害危険警報が一切載らないことを実測で確認）。気象庁の警報ページ自身が使う
  全国一括の `warning/data/r8/map.json`（gzip後約43KB）を1リクエストで読む。
  電文は官署×電文種別（VPWW55〜61）ごとに最新1件で、現象群ごとに別電文なので
  **全電文の `class10Items` を走査して「発表・継続」を合算する**（古い電文に有効な
  status は残らないことを実測確認済み）。凍結データを出すのは無より有害なので、
  per-office へのフォールバックは持たない。設計の経緯は
  [`.grill/jma-warning-r8-migration.md`](../../.grill/jma-warning-r8-migration.md)。
- **警報は官署単位で丸ごと集約してはいけない。** 全国一括の警報電文には
  各官署が担当する全区域の分が入っている（東京都なら伊豆諸島・小笠原諸島も）。
  必ず `Region.class10Codes` で絞り込む。
- **未知の警報コードは名称を捏造しない。** 「気象注意報（コードNN）」として注意報相当で扱う
  （万一警報級だった場合、過大評価より過小評価のほうが安全）。
  公式表には `42` `45`〜`47` `56`〜`58` が「未定・予約」として存在する。
- **早期注意情報は都道府県別APIを使わない。** `probability/{officeCode}.json` は最終発表時点の
  内容が更新されずに残る（実測で2か月前のデータが返った）。全国一括の `r8/map.json` は
  `reportDatetime` が最新に保たれているうえ1リクエストで済む。
- **コード表のズレは `npm run verify:jma` で検知する。** 実APIに流通しているコードのうち
  こちらが知らないものがないかを突き合わせる。ネットワークにアクセスするため
  通常のテスト実行（`npm test`）からは除外している（`*.live.test.ts`）。
- **取得元の凍結も `verify:jma` で検知する。** per-office 警報JSONの配信停止は 200 と
  過去データを返し続けたため「全国どこにも警報なし」と区別がつかず2か月半気づけなかった。
  「日本では必ず短期間に更新が入る」性質のある取得元（警報電文=3日・地震リスト=7日）に
  鮮度の下限を assert している。津波・火山はイベント駆動で何か月も静穏がありうるため
  鮮度では検知できない —— 気象庁の現行SPA（`map.html`）が同じファイルを参照しているかを
  人が確認する。
