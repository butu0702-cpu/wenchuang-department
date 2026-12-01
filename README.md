# 文創設計學系｜系所網站

以台灣土地與日常文化為靈感打造的響應式系所形象網站，包含系所介紹、學習路徑、招生聯絡資訊，以及可依年份、類別和關鍵字搜尋的歷屆榮譽牆。

## 本機預覽

這是零建置步驟的靜態網站，直接以瀏覽器開啟 `index.html` 即可。也可從專案資料夾啟動簡易伺服器：

```sh
python -m http.server 8000
```

接著瀏覽 `http://localhost:8000`。

## 榮譽牆資料

榮譽牆目前附有 8 件**示範資料**。正式公開前請以系上確認過的得獎資訊取代 `app.js` 的 `works` 陣列內容，並確認學生姓名與作品圖片已取得刊登同意。卡片視覺使用 CSS 插畫，不依賴外部圖片。

## Render 部署

專案同時附有兩種 Render 部署設定：

- **Blueprint 靜態網站**：將專案推送到 GitHub 後，在 Render 建立 Blueprint 並選擇此 repository。`render.yaml` 會建立不需要容器的靜態網站。
- **Docker Web Service**：若 Render 目前服務類型選的是 Docker，專案根目錄的 `Dockerfile` 會用 Nginx 提供網站，並在 Render 常用的 `10000` 連接埠接收流量。

若建置記錄顯示找不到 `Dockerfile`，請確認 Render 使用的 GitHub repository 與 branch 包含根目錄的 `Dockerfile`，然後重新部署。部署成功後，更新預設服務名稱可在 `render.yaml` 的 `name` 欄調整。
