# Wiki 維護

GitHub Wiki 是獨立倉庫 `ConvertZZ.wiki.git`。本專案用 **git submodule** 把它掛在 `wiki/`，與主程式一起檢視、修改。

選 submodule 而不是 subtree：Wiki 必須推到 `.wiki.git` 才會出現在 GitHub 頁面；submodule 保持這條邊界，clone 與推送都比較單純。

## 初次取得

```bash
git clone --recurse-submodules https://github.com/flier268/ConvertZZ.git
```

已經 clone 過主倉庫時：

```bash
git submodule update --init --recursive
```

## 改 Wiki

在 `wiki/` 編輯 Markdown。GitHub Wiki 的首頁是 `Home.md`，右側選單是 `_Sidebar.md`。

頁面檔名即 Wiki 路徑，例如 `語料回環修正詞典.md` 對應：

https://github.com/flier268/ConvertZZ/wiki/語料回環修正詞典

```bash
cd wiki
git add 語料回環修正詞典.md _Sidebar.md Home.md
git commit -m "docs(wiki): 說明語料回環修正詞典"
git push origin master
cd ..
git add wiki
git commit -m "chore(wiki): 更新 wiki submodule 指標"
```

只 commit 主倉庫、沒有 `git push` 子模組時，GitHub Wiki 網站不會更新。

## 更新本機 Wiki

```bash
git submodule update --remote wiki
```

或進入 `wiki/` 執行 `git pull`。
