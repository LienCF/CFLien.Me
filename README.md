# CFLien.Me

這是 [CFLien.Me](https://cflien.me/) 的 Hugo 原始碼，使用 LoveIt 主題並由 Cloudflare Pages 發布。

## 本機預覽

先取得網站與主題：

```zsh
git clone --recurse-submodules https://github.com/LienCF/CFLien.Me.git
cd CFLien.Me
hugo server
```

網站與 Cloudflare Pages 統一使用 Hugo Extended 0.164.0。搜尋由 LoveIt 內建的 Lunr 2.3.9 與 lunr-languages 1.20.0 索引提供，不需要 Node.js、Algolia 或其他外部搜尋服務。

## 驗證

```zsh
python3 scripts/check_site.py
```

驗證會在暫存目錄執行乾淨建置，並檢查：

- Hugo warning
- Lunr 搜尋索引
- 內部連結與靜態資源
- 網站標題、語系及 canonical URL
- 已淘汰的部署檔案與敏感設定
- 不應進入版本控制的產生物

## Cloudflare Pages

Cloudflare Pages 專案使用以下設定：

| 設定 | 值 |
| --- | --- |
| Production branch | `main` |
| Build command | `hugo --gc --minify` |
| Build output directory | `public` |
| Environment variable | `HUGO_VERSION=0.164.0` |

`public/` 與 `resources/_gen/` 都是建置產生物，不應提交到 Git。

## pages.dev 導向

`functions/_middleware.js` 是 Cloudflare Pages Function，會把 `cflien-me.pages.dev` 與各次部署的 `*.cflien-me.pages.dev` 以 301 導向 `https://cflien.me`，避免重複內容被索引，也避免掃描器流量被算進網站分析。行為測試在 `scripts/test_pages_dev_redirect.mjs`，`check_site.py` 會一併執行。注意這也會讓分支預覽部署導回正式站。

## 封面圖與 LCP

- 每篇文章的封面放在 `static/images/covers/<slug>.png`，執行 `zsh scripts/optimize_covers.zsh` 會產生 `.avif`、`.webp`，以及首頁摘要卡用的 10:3 裁切版 `-preview.avif`、`-preview.webp`（1300×390）。既有輸出會保留，加 `--force` 才會全部重新編碼。
- 文章頁與首頁最新一篇的封面以 eager 方式載入並在 `<head>` 預載，其餘封面維持 lazyload。
- Hugo 會從 `layouts/home.headers` 產生 Cloudflare Pages 的 `_headers`，為首頁與每篇文章加上 stylesheet 與封面圖的 `Link: rel=preload`，Cloudflare 會據此送出 103 Early Hints。

## 版面位移（CLS）

- 主題以非阻塞方式載入 Font Awesome，因此 `assets/css/_custom.scss` 會先保留圖示的寬度，避免樣式套用後選單與文章資訊列換行。Font Awesome 升級主版本時需重新確認這個尺寸。
- Markdown 圖片由 `layouts/_default/_markup/render-image.html` 處理，適用於 PNG、JPEG、GIF 與 WebP，來源可以是 `static/` 底下以 `/` 開頭的路徑，或文章 page bundle 內的檔案。用主題的 `image` shortcode 插入的圖片不會經過這裡，若是上述格式的本機圖片，會因為沒有預留空間而無法通過 `check_site.py`。
- 上述圖片會加上 `width`、`height`、`--img-ratio` 與 `--img-width`，CSS 只在 lazyload 佔位圖顯示期間使用後兩者。載入後的顯示尺寸，`static/` 圖片與原本相同，page bundle 圖片改為與 `static/` 圖片一致。
- 螢幕縮放達 1.75x 以上時，佔位以一半像素寬度計算，與瀏覽器選用 2x 圖片後的尺寸一致。介於 1x 與 1.75x 之間時（例如 Windows 的 125% 與 150%），佔位以完整像素寬度計算，圖片載入後若比欄寬窄，佔位會比實際圖片大，載入時仍會位移一次。
- `check_site.py` 會檢查圖示樣式、三條圖片樣式與圖片屬性，其中 PNG 與 WebP 會再比對檔案的實際像素尺寸。其他格式，以及輸出為相對路徑或絕對網址的圖片不在檢查範圍內。
