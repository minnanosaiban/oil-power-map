# 製油所 × 油槽所 × 火力発電所マップ（試作版）

https://minnanosaiban.github.io/oil-power-map/

日本の製油所、油槽所、火力発電所を重ねて見る地図です。2026年12月16日時点の公開情報をもとにしています。

## 掲載範囲と注意

- 製油所：19か所。
- 油槽所：65件。全国すべてではありません（特にENEOSと出光は抜けがあります）。46件は会社の公式ページ、19件は地図・電話帳サイトなどが根拠で、後者は現存の確度が低めです。
- 火力発電所：Global Energy Monitor（GEM）のデータにある日本の201か所（中止された計画は除く）。石炭は30MW以上、石油・ガスはおおむね50MW以上が対象で、小規模な発電所は含まれません。
- 御坊1号機、袖ケ浦1号機、根岸、赤穂、渥美、豊前、伊達の各発電所は、GEMの記載を公開情報で補正しています（内容は各発電所の吹き出しに表示）。ほかの発電所は個別に照合していません。
- GEMに日本語名がない発電所の名称は、公開資料で確認して追加しています（[data/names_ja.js](data/names_ja.js)。一部は二次資料）。確認できないものは英語のままです。
- 位置はおおよそです。油槽所は住所を国土地理院の住所検索で変換したため、町・丁目の単位までのものがあります。重なる印は少しずらしています。製油所の位置は、各社公式サイトの住所を国土地理院の住所検索で変換したもので、敷地内の代表地点です（事業所が複数地区に分かれる場合は主な1地区）。麻里布・昭和四日市・大阪国際石油精製は、変換結果が敷地から外れたため、地理院地図の施設表記に合わせて調整しています。発電所の位置はGEMの値です。
- 発電所の吹き出しの距離は直線距離で、燃料の供給元を示すものではありません。
- 会社の印は頭文字で、各社の公式ロゴではありません。各社とは関係のない個人の制作物です。

## 主な出典

- [石油連盟：製油所の所在地と原油処理能力（2026年4月末現在）](https://www.paj.gr.jp/sites/default/files/2026-06/paj-04_refining%20capacities_202604r.pdf)
- 油槽所：[東西オイルターミナル](https://www.tozai-ot.jp/office/)、[出光ターミナルネットワーク](https://idemitsu-tn.co.jp/corporate/location/)、[コスモ石油](https://www.cosmo-energy.co.jp/ja/company/group/cosmo-coc/office.html)、[キグナス石油](https://corp.kygnus.jp/company/list)、[全農エネルギー](https://zennoh-energy.co.jp/company/zennoh-energy/network/)、[伊藤忠エネクス](https://www.itcenex.com/ja/corporate/network/index.html) ほか
- 火力発電所：Global Energy Monitor, Global Coal Plant Tracker, July 2026 release. / Global Energy Monitor, Global Oil and Gas Plant Tracker, August 2026 release.（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)。日本分を抽出し、発電所単位に集約して加工）
- 補正の根拠：[関西電力の廃止・休止の発表](https://www.kepco.co.jp/corporate/pr/2025/pdf/20250926_1j.pdf)
- 地図：[地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)、[Leaflet](https://leafletjs.com/)
