# RideTogether 台灣離線地圖

RideTogether App 使用的離線導航圖資與地點資料。App 會自己下載、驗證和更新，不需要手動處理。

## 內容
- `taiwan.tar`：台灣機車版道路圖資（Valhalla 格式），由 OpenStreetMap 加工，補上快速道路、禁行機車等規則
- `places.sqlite`：台灣店家與地點
- `basemap.pmtiles`：台灣離線底圖（含澎湖、金門、馬祖），由 Protomaps 圖磚篩選並改寫分類
- `manifest.json`：版本、分塊與 SHA-256

## 授權與來源
本資料庫依 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 釋出。

- © OpenStreetMap 貢獻者，ODbL 1.0（經 Geofabrik 取得，已加工）
- [Protomaps](https://protomaps.com) Basemap 2026-12-23（資料來自 OpenStreetMap，ODbL 1.0；低縮放級含 Natural Earth 公有領域資料）
- Overture Maps Foundation Places 2026-12-16.0，CDLA Permissive 2.0；其中 Foursquare 來源的部分為 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)（Copyright 2024 Foursquare Labs, Inc.），已合併、篩選並改寫格式
- 交通部觀光署「觀光資訊資料庫」、台灣中油「加油站服務資訊」、經濟部商業發展署「全國5大超商資料集」，依[政府資料開放授權條款第1版](https://data.gov.tw/license)使用

資料可能有錯漏，實際路況與禁行規定以現場標誌為準。
