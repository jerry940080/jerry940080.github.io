# CLAUDE.md — 旅のしおり 首頁（jerry940080.github.io）

> 使用者以繁體中文溝通，回覆請一律使用繁體中文。

## 這個 repo 是什麼
`https://jerry940080.github.io/` 的首頁：把使用者所有行程網站集中在一頁（版面 B：左邊路線地圖、右邊依年份的時間軸卡片）。
每個行程仍是**各自獨立的 repo**（從 `trip-template` 開出來，用 trip-guide skill 做），這裡只放入口，不放行程內容。

## 檔案
- `index.html`：整個首頁（CSS／JS 內嵌，不用框架）。
- `land.js`：地圖海岸線 `const LAND`（Natural Earth 10m，範圍東經 117–147、北緯 20–46.5，涵蓋日本、台灣、韓國）。
  行程跑出這個範圍（例如歐洲）時，用 trip-guide skill 的 `scripts/make_geo.py --src world` 重產並放大範圍。

## 版面
- **電腦（>640px）**：左邊路線地圖（600×440，sticky）＋右邊依年份的時間軸卡片；滑過卡片或路線互相標亮。
- **手機（≤640px，使用者看過 M1／M2／M3 三款樣板後選 M3）**：上面地圖（390×330、標籤字 15），下面卡片左右滑（scroll-snap），
  滑到哪一張地圖就只亮那一趟、下方圓點跟著動；點地圖上的路線會捲到那張卡片。卡片順序：旅途中 → 規劃中（近到遠）→ 已完成（新到舊）。
  `drawMap(trips,el,w,h,fs,legEl,c)` 桌機與手機共用（c 是國家分頁），台灣小框大小依地圖高度算。兩套 DOM 都會畫，用 CSS 切換顯示。
- **國家分頁（使用者看過 A／B／C 三款樣板後選 A）**：地圖上方（手機在地圖上方）一排「全部／日本／台灣」分頁，記在 localStorage `hub-tab`。
  選日本或台灣時，地圖只畫那一國並自動框範圍（台灣框整個島、不用小框），時間軸／橫滑卡片也只留那一國；「全部」維持原本的日本大圖＋台灣小框，卡片多一個國家標籤。
  國家看 trip.json 的 `country`（`"jp"`／`"tw"`），沒寫就看 `places` 是否全在台灣（含金門、馬祖），其餘算日本。要加第三個國家時，在 `CN` 加一筆並調整 `ctry()`。
- **加到主畫面**：`manifest.webmanifest`＋`icons/`（「旅」字＋虛線路線，PIL 畫的）。`scope` 刻意設成 `/index.html`，
  點進行程網站時會開在 App 內建的瀏覽器（有「完成」鈕可回來），不會卡在沒有返回鍵的全螢幕裡。**仍然不裝 service worker**。

- **trip-tools 入口（2026-11-19）**：標題列右邊一顆膠囊按鈕「🧰 trip-tools 記帳・回憶錄排版」連到 `/trip-tools/`（同分頁開）；手機版只留「🧰 trip-tools」，和摘要文字上下疊在右邊，標題不換行。

## 資料怎麼來（每次打開首頁時即時讀）
1. GitHub 公開 API `users/jerry940080/repos`：挑出有 GitHub Pages、或有 `trip` 標籤的 repo（排除本 repo 與 fork）。
2. 讀每個行程網站上的 `/<repo>/trip.json`（同網域，不受 API 次數限制）。讀得到就是一張卡；讀不到但有 `trip` 標籤的，顯示 repo 簡介＋「網站未上線」。
3. API 讀不到（離線、未登入每小時 60 次用完）→ 沿用 localStorage `hub-trips-v1` 快取；連快取都沒有才用程式裡的 `KNOWN` 清單直接讀 trip.json。
4. 狀態（還有 N 天／旅途中／已完成）依日本時間的今天當場算；網址加 `?today=2027-02-12` 可模擬。

## trip.json 格式（放在各行程網站的根目錄，也就是 Pages 發布的那個分支）
```json
{"v":1,"title":"熱海・伊豆・靜岡","sub":"一行副標","start":"2027-02-10","end":"2027-02-17","tentative":false,
 "route":["TPE","NRT"],"color":"#c67139","kanji":"熱海","cover":"cover.jpg",
 "places":[["成田",35.773,140.388],["品川",35.629,139.739]]}
```
- `places` 依行程順序，地圖照這個順序連線（去過畫實線、規劃中畫虛線）。
- `cover` 是相對於行程網站的路徑；空字串就用 `color` 色塊＋`kanji` 大字。`tentative:true` 加「日期暫定」標籤。
- `country`（選填）：`"jp"` 或 `"tw"`，決定放在哪個分頁；不寫就依 `places` 自動判斷。

## 目前的行程（2026-10-28）
| repo | 發布分支 | 備註 |
|---|---|---|
| IzuAtami-trip | claude/read-izuatami-trip-37v8zi | 2027/2/10–17 熱海・伊豆・靜岡，封面 `cover.jpg` |
| 2025-osaka-kanazawa-miokokoen-nagano-tokyo | claude/friendly-cray-yhb83r | 2025/2/22–3/2 北陸・信州・東京（已完成） |
| Osaka_Kyoto_Kobe | claude/optimistic-meitner-x1spay | 2027/5/27–6/3（暫定日期） |
| TaiwanTrip2026 | claude/itinerary-url-template-e2g0to | 2026/9/26–10/5 台灣（已完成），封面 `assets/img/jiufen-1.jpg` |
| 2027-taiwan | main | 2027/5/24–28 台東・花東縱谷・東海岸（暫定日期），無封面 |
| Oita_Fukoka_2026 | main | 2026/2/25–3/2 大分・由布院・日田・福岡・小倉（已完成，回憶錄模式），封面 `cover.jpg`（金鱗湖鳥居） |

## 注意
- **不要在這個 repo 裝 service worker**：它在網域根目錄，scope `/` 會攔到底下所有行程網站。
- 各行程網站的 `sw.js` 共用同一個網域的 Cache Storage，activate 時只能清自己前綴（`izu-`／`kyu-`／`hkr-`／`tte-`）的舊快取，不能 `k!==V` 全刪。2026-10-28 已全部修好；Osaka_Kyoto_Kobe、TaiwanTrip2026 沒有 service worker。
- 地圖：台灣的點自動放進小框（選四個角落裡沒壓到路線點的那個），其餘依所有點自動框範圍。
- 驗證：本機用一個資料夾把各行程 repo 以 symlink 掛成子目錄、`python3 -m http.server`，Playwright 用 `page.route` 假造 GitHub API 回應。

## 去過的四趟日本（2026-12-08 使用者問答，公開可用的部分）
做回憶錄時參考；各趟細節在各自 repo 的 CLAUDE.md。私人的部分使用者自己留存，不寫進 repo。
| 時間 | 地區 | 旅伴 | 有沒有 repo |
|---|---|---|---|
| 2023/2（約 6 天） | 大阪・京都 | 兩位大學朋友 | 沒有 |
| 2023/10/4–11 | 大阪・京都・宇治・神戶・姬路 | 國中同學 | Osaka_Kyoto_Kobe（改編給叔叔阿姨的版本） |
| 2025/2/22–3/2 | 北陸・信州・東京 | 國中同學 | 2025-osaka-kanazawa-miokokoen-nagano-tokyo |
| 2026/2/25–3/2 | 大分・由布院・日田・福岡・小倉 | 國中同學 | Oita_Fukoka_2026 |
- **2023/2（第一次去日本）**：學生時期寒假，朋友臨時起意，出發前五天才訂機票飯店，前一天跑回家拿護照（家人幫忙辦急件）再衝回高雄搭飛機。
  住 Hotel Mikado → 京都一晚 → 新今宮的飯店（浴室地上有一坨屎，朋友拍給店員看說 "there's a shit on the floor"）。行程多半朋友排，主要逛商店街、清水寺、日本橋、美國村；記得一家蛋包飯不錯。
  一句話：「還是要找適合的旅伴一起出國；認清自己不喜歡漫無目的、換個國家逛街的感覺。」同年 10 月就自己排了一趟。
- **排行程的演變**：Excel（2023/10 開始）→ 用 Gemini／ChatGPT／Claude 查資料 → 請 Claude 做行程網站與 App；交通查詢一直很嚴謹，新幹線、JR、私鐵、計程車、自駕都搭過；步調每次依上一次的回饋調整。
- **喜歡的旅行**：視覺衝擊的風景、特地訂兩間比較高價的餐廳、每趟一點新嘗試（自己排 → 雪國嚴苛交通 → 自駕）、兩個人晚上在街上逛著聊天。
- **想去還沒去**：《你的名字》的取景地、南九州的懸崖神社、瀨戶內海的漩渦、京都秋季的楓葉電車、北海道的公路美景。
