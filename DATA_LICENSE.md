# データのライセンスと出典

このリポジトリの **コード** は MIT License（`LICENSE`）です。
`data/` と `events/` の **データ** は、以下の取得元のデータを加工して作成したもので、それぞれの取得元の利用条件に従います。取得元の一覧と詳細は `meta/sources.yml` にあります。

| ディレクトリ | 取得元 | ライセンス | 出典表記 |
|---|---|---|---|
| `data/houjin/` と、events の `source=houjin` | 国税庁 法人番号公表サイト | [公共データ利用規約(第1.0版)](https://www.houjin-bangou.nta.go.jp/riyokiyaku/index.html)（CC BY 4.0 互換） | 国税庁法人番号公表サイト（国税庁）（https://www.houjin-bangou.nta.go.jp/）を加工して作成 |
| `data/food_permit/` `data/hotel/` `data/barber/` `data/beauty/` `data/public_bath/` `data/cleaning/` `data/hall/` `data/animal_business/` | 長野県 食品・生活衛生課オープンデータ | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)（[長野県オープンデータ利用規約](https://www.pref.nagano.lg.jp/dx-promo/kensei/tokei/johoka/opendata/documents/riyoukiyaku.pdf)） | このデータベースは、以下の著作物を改変して利用しています。食品営業許可施設一覧・旅館業施設一覧・理容所一覧・美容所一覧・公衆浴場一覧・クリーニング所一覧・興行場一覧・第一種動物取扱業者一覧、長野県、クリエイティブ・コモンズ・ライセンス表示4.0国際 |
| `data/population/` | 長野県 毎月人口異動調査（統計ステーションながの） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)（[統計ステーションながの 利用規約](https://tokei.pref.nagano.lg.jp/terms-service)） | このデータベースは、以下の著作物を改変して利用しています。毎月人口異動調査、長野県、クリエイティブ・コモンズ・ライセンス表示4.0国際 |
| `data/bus_stop/` `data/bus_route/` | 松本市 GTFS-JP（松本駅・バスターミナル発着バス、地域連携バス。GTFSデータリポジトリ経由） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) | このデータベースは、以下の著作物を改変して利用しています。松本駅・バスターミナル発着バス・地域連携バス（GTFS-JP）、松本市、クリエイティブ・コモンズ・ライセンス表示4.0国際(https://creativecommons.org/licenses/by/4.0/deed.ja) |
| `data/land_price/` | 国土数値情報 地価公示データ（国土交通省） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)（[使用許諾条件](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-L01-2026.html)） | 「国土数値情報（地価公示データ）」（国土交通省）（https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-L01-2026.html）を加工して作成 |
| `data/station_ridership/` | 国土数値情報 駅別乗降客数データ（国土交通省） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)（[使用許諾条件](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-S12-2024.html)） | 「国土数値情報（駅別乗降客数データ）」（国土交通省）を加工して作成 |
| `data/food_permit/20202.ndjson` | 厚生労働省 食品衛生申請等システム オープンデータ（松本市の食品営業許可） | [公共データ利用規約(第1.0版)](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0)（[このサイトの規約](https://i2fas.mhlw.go.jp/termsofuse.htm)） | 出典: 「食品衛生申請等システム」(厚生労働省)を加工して作成 |
| `data/{barber,beauty,hotel,public_bath,cleaning,hall}/20202.ndjson` | 松本市 生活衛生施設（LinkData、松本市 DX推進本部） | CC BY 4.0（松本市のページ。LinkData のファイルのヘッダーは CC BY 3.0） | 出典: 松本市オープンデータ「生活衛生施設」(松本市 DX推進本部)を加工して作成 |
| `data/iryo/` | 厚生労働省 医療情報ネットのオープンデータ（病院・診療所・歯科診療所・助産所・薬局の施設票） | [公共データ利用規約(第1.0版)](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0) | 出典: 医療情報ネットのオープンデータ(厚生労働省)を加工して作成 |
| `data/rss/` | 安曇野市・松本市 公式ウェブサイトの RSS | 各市の著作権・免責事項（権利は市に帰属。私的使用・引用以外の転載不可） | タイトル・URL・日付のみを保存し、本文は保存しない。表示は市のページへのリンクとして扱う |
| `meta/geo/` | 国土交通省 位置参照情報（街区レベル 24.0a・大字町丁目レベル 19.0b、いずれも2025年） | [位置参照情報利用約款](https://nlftp.mlit.go.jp/isj/agreement.html)（無償。転載・加工物の提供は出典明記） | 「街区レベル位置参照情報」「大字・町丁目レベル位置参照情報」国土交通省（2025年）を加工して作成 |
| `meta/basemap/`、`site/data/basemap_*.json` | OpenStreetMap | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)（このデータベースを公開・改変する場合も ODbL） | © OpenStreetMap contributors |
| `site/data/<市コード>.json` | 上の各データを組み合わせた集計 | 含まれる各データの条件に従う（OSM 由来のデータは含まない） | 各データの出典表記をファイル内の `attribution` に記載 |

## 加工の内容

- 対象の市町村の行だけを抜き出し、必要な列だけを残しています（許可リスト方式）。
- 文字を Unicode NFKC で正規化し、住所の表記揺れ（ハイフン類など）をそろえています。
- 住所から地区（旧町村・大字）を付け足しています。
- 動物取扱業（`data/animal_business/`）は、事業所名称を保存せず、所在地を地区（大字）までに丸めています（個人の自宅を特定しないため）。
- 前回との差分から「変化イベント」（`events/`）を作っています。

## 免責

- このデータは取得元のデータを機械的に加工したものです。正確性は保証しません。
- 法人番号のデータは、国税庁が提供するデータを利用していますが、サービスの内容は国税庁によって保証されたものではありません。
- 閉鎖・閉店などの変化を、特定の事業者への評価として扱わないでください。
