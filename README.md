# AI 工具收藏站

繁體中文的靜態筆記站。第一版只收錄 Gemini Notebook（原名 NotebookLM）。頁面是純 HTML 與 CSS，沒有框架，也不需要建置。

預定放在 GitHub Pages 子路徑 [https://liuhsukuan.github.io/ai-tools-collection/](https://liuhsukuan.github.io/ai-tools-collection/)。站內連結與樣式都用相對路徑，換目錄時不用改網址。

## 網站結構

```
index.html                      首頁：簡介與工具卡片
tools/gemini-notebook.html      工具頁
assets/style.css                樣式
assets/favicon.svg              圖示
sitemap.xml                     給搜尋引擎的網址清單
robots.txt                      爬蟲規則，並指向 sitemap
```

`sitemap.xml` 的網址以 `https://liuhsukuan.github.io/ai-tools-collection/` 為準。

## 本機預覽

在專案的上一層用子路徑提供檔案，才能同時檢查相對路徑：

```bash
mkdir -p /tmp/preview
ln -sfn "$PWD" /tmp/preview/ai-tools-collection
python3 -m http.server 43123 --directory /tmp/preview
```

瀏覽器開啟 `http://127.0.0.1:43123/ai-tools-collection/`。

## 如何新增一個工具

1. 複製 `tools/gemini-notebook.html`，改名成 `tools/工具網址.html`。
2. 改該頁的 `<title>`、meta description，以及標題和內文。站內連結維持相對路徑（樣式是 `../assets/style.css`，回首頁是 `../index.html`）。
3. 在 `index.html` 的工具列表加一張卡片，寫上名稱、一句話功能、適合誰，並連到新頁。
4. 在 `sitemap.xml` 加一筆完整網址，例如 `https://liuhsukuan.github.io/ai-tools-collection/tools/工具網址.html`。
5. 只寫手上那份資料裡有的事實、價格和連結。方案若會變動，註明查核日期。

每頁都要有自己的 `<title>` 和 meta description。
