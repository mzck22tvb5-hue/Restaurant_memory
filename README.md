# Derrick Dine Map（全新乾淨版）

**使用步驟**
1. 把 `index.html` 與 `app.v2.js` 內的 `YOUR_GOOGLE_MAPS_API_KEY` 換成你的金鑰（同一把）。
2. 在 Google Cloud Console 啟用：**Maps JavaScript API**、**Places API (New/v1)**；（可選）**Geocoding API**。
3. 若有限制金鑰來源，加入：`https://你的帳號.github.io/*` 與 `https://*.github.io/*`。
4. 上傳整包到新 GitHub repo → Settings → Pages：`Deploy from a branch / main / (root)`。
5. 以無痕視窗開新網址；若更新版本，修改 `app.v2.js?v=2001` 的數字即可破快取。

**與舊版完全隔離**
- LocalStorage key：`derrick-dine-map:v2`
- Service Worker：`sw.v2.js`（快取名 `derrick-dine-map-cache-v2`）
- 主 JS：`app.v2.js`（加版號查詢參數）
