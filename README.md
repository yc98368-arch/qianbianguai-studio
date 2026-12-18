# 千變怪工作室官網

SOMA 腦科學桌遊的官方網站，單頁純 HTML／CSS／JavaScript，不需要安裝或編譯。

- 線上網址（GitHub Pages）：https://yc98368-arch.github.io/qianbianguai-studio/
- 部署方式：推到 `main` 分支後，GitHub Pages 會在 1 到 2 分鐘內自動更新。

## 檔案

| 檔案 | 內容 |
|---|---|
| `index.html` | 整個網站，樣式在 `<style>`、互動在最下面的 `<script>` |
| `img/*.webp` | 角色圖（已去背、縮到 640px 內）、工作室頭像 `studio.webp`、主機外觀 `ultra.webp` |
| `.nojekyll` | 讓 GitHub Pages 直接提供檔案，不經過 Jekyll |

## 常改的地方

- **角色列**：`index.html` 最下面 `<script>` 裡的 `C` 陣列，每列是 `[圖檔名, 名稱, 類別, 一句說明]`。新增角色時把圖放進 `img/`，再加一列。
- **成員**：最下面 `<script>` 的 `T` 陣列。換照片時把照片放進 `img/team/`（建議 4:5 直式、寬 600px 內的 .webp 或 .jpg），再把該成員的 `photo` 改成 `team/檔名`。目前除了楊承鑫，其他人暫用工作室頭像 `studio.webp`。
- **中英文**：固定文字寫在 HTML，英文放在同一個元素的 `data-en` 屬性。程式產生的內容（角色、試玩、活動、成員）在各陣列裡同時有中文與英文欄位。右上角 EN／中 切換，會記住使用者的選擇，第一次造訪依瀏覽器語言決定。
- **活動紀錄**：`R` 陣列，每列是 `[日期, 照片路徑, 中標題, 英標題, 中說明, 英說明, 中標籤, 英標籤, 數字列]`，照片放 `img/events/`。
- **作品與試玩**：`W` 陣列。
- **試玩區**：`P` 陣列是可以出的牌，`phaseOf` 決定低迷、平穩、亢奮的出牌上限。
- **配色**：`<style>` 開頭的 `:root`，`--blue` 千變怪藍、`--navy` 墨色、`--yel` 黃色。
- **深色模式**：用 `light-dark()` 和 `prefers-color-scheme` 自動切換。
- **字型**：Google Fonts 的 Noto Sans TC 與 Anton。

## 本機預覽

直接用瀏覽器開 `index.html`，或在資料夾內執行 `python3 -m http.server` 後開 http://localhost:8000 。

## 安全注意

- 這是靜態網站，沒有後端、表單或資料庫，也沒有任何金鑰或密碼，請不要把帳號密碼放進這個專案。
- 外部資源只有 Google Fonts 和 Instagram 連結。
- 角色圖與文字皆為千變怪工作室原創，原始高解析度圖稿不在這個專案裡。
