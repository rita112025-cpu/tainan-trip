# 台南・府城慢行 — 離線可用的行程 PWA

純前端，無框架、無建置步驟、無後端、不需任何 API Key。

```
index.html            主程式（HTML + CSS + JS 全部在這裡）
data.js               ← 只需要改這個檔案
manifest.webmanifest  PWA 安裝設定
sw.js                 Service Worker（離線快取）
icons/                192 / 512 / maskable 圖示
```

---

## 1. 本機執行

Service Worker 不能用 `file://` 開啟，必須走 http。`localhost` 是唯一豁免 HTTPS 的來源。

```bash
cd tainan
python3 -m http.server 8000
```

瀏覽器開 `http://localhost:8000`

**手機同網段實測**（導航按鈕一定要用真手機測）：

```bash
# 先查電腦 IP
ipconfig getifaddr en0     # macOS
hostname -I                # Linux
ipconfig                   # Windows
```

手機開 `http://<你的IP>:8000`。
注意：此時是 http 不是 localhost，**Service Worker 不會註冊**，導航與畫面仍可測，離線功能要等部署後才能測。

---

## 2. 改成你的行程

只動 `data.js`：

| 欄位 | 說明 |
|---|---|
| `startDate` | 出發日 `YYYY-MM-DD`。**其餘所有日期自動推算**，不用逐天填 |
| `travelMode` | `driving` / `walking` / `transit` / `bicycling` |
| `transport[].dayIndex` | 第幾天（0 起算） |
| `stays[].checkIn/checkOut` | 第幾天入住／退房（0 起算） |
| `days[].stops[]` | `lat` / `lng` 必填；`placeId` 選填（填了導航更精準） |
| `stops[].tag` | 填 `吃` 會變磚紅色標籤 |
| `stops[].note` | 含 `⚠️` 會自動轉紅字 |

**怎麼拿座標**：Google Maps 網頁版右鍵地點 →「這是哪裡？」→ 複製顯示的兩個數字。
**怎麼拿 placeId**：非必要，留空即可。

---

## 3. 部署（要有 HTTPS 才能安裝成 App）

擇一，兩者都免費且自動附 HTTPS：

**GitHub Pages**
```bash
git init && git add . && git commit -m "tainan trip"
git branch -M main
git remote add origin git@github.com:<你的帳號>/<repo>.git
git push -u origin main
# GitHub → Settings → Pages → Source: main / (root)
```
若 repo 不是根網域，網址會是 `https://<帳號>.github.io/<repo>/`。
本專案所有路徑都用相對路徑（`./`），子目錄可正常運作。

**Cloudflare Pages**：直接把資料夾拖進 Pages 的 Direct Upload。

---

## 4. 驗收清單

部署後用手機實測：

- [ ] 開啟網址，四個分頁都能切換
- [ ] 任一「導航」按鈕 → 正確喚起 Google Maps 且座標對得上
- [ ] 「開啟今日路線」→ 路線含正確的起點／中繼點／終點
- [ ] 行前準備勾選 → 關掉重開，勾選狀態還在
- [ ] iOS：Safari 分享 →「加入主畫面」；Android：Chrome 選單 →「安裝應用程式」
- [ ] 安裝後開飛航模式 → App 仍能開啟並顯示完整行程

DevTools 檢查（桌面 Chrome）：
`Application → Service Workers` 顯示 activated → `Network` 勾 Offline → 重新整理，頁面應仍可顯示。

---

## 5. 已知限制

- **地圖圖磚不離線**。導航是把你踢到 Google Maps App，那一段要網路。要真離線請先在 Google Maps 內下載台南的離線地圖。
- **iOS 的快取可能被系統清除**。Safari 採 LRU 淘汰，長期未開啟的網站資料會被刪。出發前一天實機開一次最保險。
- **iOS 沒有自動安裝提示**，只能從 Safari 分享選單手動加入主畫面；在其他 App 的內建瀏覽器開連結會沒有這個選項。
- **改了檔案要更新版本號**。`sw.js` 第一行的 `tainan-v1` 要改成 `v2`、`v3`…，否則使用者一直拿到快取的舊版。
- **Maps URLs 有 2048 字元上限**。單日站點過多時中繼點會被截斷（程式中保守取 8 個）；waypoints 的官方數量上限我未查證，實測為準。
- **`data.js` 內的行程是範例**，座標／地址／營業時間取自 Google Places 2026-08-20 查詢結果，出發前請自行複查。
