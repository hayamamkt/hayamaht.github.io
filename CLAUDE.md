# 葉山的部屋（blog.hayama.one）

Hugo 部落格，主題 `hugo-theme-stack`（git submodule，在 `themes/`）。

## 溝通

- 全程使用台灣正體中文，不用簡體字與中國用語。
- 使用者常用口語描述內容，由 Claude 整理成文章；發佈前先給使用者看草稿。

## 寫文章

- 文章放 `content/post/<slug>/index.md`（page bundle），圖片放同一個資料夾。
- Front matter 用 TOML（`+++`），參考 `content/post/sigiroll-chronicles/index.md`。
- 網址是 `/p/<slug>/`；封面用 front matter 的 `image`。
- `date` 不能晚於現在時間（含時區 `+08:00`），否則 Hugo 不會發佈。
- 網站是三語：中文 `index.md` 在根目錄（`/p/<slug>/`），英文 `index.en.md`、日文 `index.ja.md` 放同一個資料夾，網址是 `/en/p/<slug>/`、`/ja/p/<slug>/`，圖片共用。`categories` 英文用 `Game Development`／`Life`，日文用 `ゲーム開発`／`生活`。英文、日文版可有可無；新增選單或頁面時，`hugo.toml` 的 `languages.en`、`languages.ja` 也要一起加。
- 英文、日文版都是 AI 翻譯，內文最上面要放一行提醒（front matter 之後）：英文 `> This translation is an AI draft and may read a little awkwardly.`，日文 `> この翻訳は AI による下書きです。不自然な部分があるかもしれません。`
- 日文的名稱跟 hayama.one 一致（例：希戟羅戰記＝シギロール戦記、葉山的部屋＝葉山の部屋、開發日誌＝開発日誌，怪物名稱見 hayama-one-web 的 `scripts/translate.mjs`）。
- 截圖等檔案在使用者電腦上時，請使用者直接傳進對話。
- iPhone 照片靠 EXIF 標記旋轉，Hugo 縮圖不會套用（封面會躺著）。放進文章前先把像素轉正、拿掉 EXIF（例如 Pillow 的 `ImageOps.exif_transpose` 後不帶 EXIF 存檔），並確認沒有 GPS 定位資訊。

### 每天一篇

- 使用者希望每天寫一篇，主題不限：平常是開發紀錄，有時是出門、找朋友聊天等生活記事。
- 當天的事寫成當天的一篇，不要補進前一天的文章。

### 生活文章

- `categories` 用「生活」，英文版用 `Life`；`tags` 放地點、活動等（例如 `台北`、`淡水`、`單車`）。
- 照片看不出名稱的地點（河、橋、店）不要自己猜，問使用者或不寫。

### 遊戲相關文章

寫之前先讀該遊戲的介紹檔（`docs/games/<slug>.md`），照裡面的「對外口徑」與「不要提」清單寫。

**遊戲總表**

| 遊戲 | 介紹檔 | 遊戲專案（正本位置） |
|---|---|---|
| 希戟羅戰記 Sigiroll Chronicles | `docs/games/sigiroll-chronicles.md` | 使用者電腦上的 `SixSidedSummer/`，正本 `docs/blog-brief.md` |

- 介紹檔是副本，正本由各遊戲專案的 Claude 維護；資料不足時可以請使用者轉問遊戲那邊。
- 新遊戲：照 `docs/games/_template.md` 建介紹檔，並在上表加一列。
- 網站分類：遊戲文章的 `categories` 都用「遊戲開發」，`tags` 放遊戲英文名稱（例如 `Sigiroll Chronicles`）。
- 發佈新文章後，把網址加到該遊戲介紹檔的「已發佈文章」。
- 文章結尾不要放「itch.io 試玩＋填問卷」那段（問卷已在 2026-12-20 關閉），中英日三語都不放。已發佈的舊文章不用改。
- **不要爆雷**：新招式、新機制、隱藏要素這類玩家該自己發現的東西，先藏起來：不寫招式名稱和規則、不放會透露內容的截圖或圖說，最多留一句提示（例如「內容保密」）。不確定算不算爆雷就先藏，草稿時再問使用者。

## 發佈流程

1. 在工作分支提交 → 開 PR 到 `main` → 使用者同意後才合併。
2. 合併後 GitHub Actions（`.github/workflows/hugo.yml`）自動建置部署到 GitHub Pages。
3. 驗證部署時，不要只看「成功」：讀 build job 日誌，確認沒有 `found no layout file`、頁面數合理、上傳清單有新文章。

## 注意事項

- `public/`（建置輸出）和 `resources/_gen/`（Hugo 快取）都已加入 `.gitignore`，不要提交。
- 本機建置要先 `git submodule update --init`；CI 用 Hugo 0.140.0 extended。
- 搜尋、封存頁用 `hidden: true` 排除在 RSS 外；不要用 `build.list: never`（會讓側邊小工具找不到頁面）。
- 社群選單的 Facebook、Instagram 圖示在 `assets/icons/`（主題沒內建，刪掉會讓建置失敗）。
