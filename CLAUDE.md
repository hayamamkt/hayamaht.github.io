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
- 截圖等檔案在使用者電腦上時，請使用者直接傳進對話。

### 遊戲相關文章

- 《希戟羅戰記 Sigiroll Chronicles》：寫之前先讀 `docs/sigiroll-chronicles-brief.md`，照裡面的「對外口徑」與「不要提」清單寫。
- 該檔是副本，正本由遊戲專案的 Claude 維護；資料不足時可以請使用者轉問遊戲那邊。
- 發佈新文章後，把網址加到該檔的「已發佈文章」。

## 發佈流程

1. 在工作分支提交 → 開 PR 到 `main` → 使用者同意後才合併。
2. 合併後 GitHub Actions（`.github/workflows/hugo.yml`）自動建置部署到 GitHub Pages。
3. 驗證部署時，不要只看「成功」：讀 build job 日誌，確認沒有 `found no layout file`、頁面數合理、上傳清單有新文章。

## 注意事項

- `public/` 是建置輸出，已加入 `.gitignore`，不要提交。
- 本機建置要先 `git submodule update --init`；CI 用 Hugo 0.140.0 extended。
- 搜尋、封存頁用 `hidden: true` 排除在 RSS 外；不要用 `build.list: never`（會讓側邊小工具找不到頁面）。
- 社群選單的 Facebook、Instagram 圖示在 `assets/icons/`（主題沒內建，刪掉會讓建置失敗）。
