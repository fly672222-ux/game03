# 摸魚辦公室｜老闆來了！

一款免安裝、可直接在瀏覽器遊玩的繁體中文小遊戲。玩家需要在「認真工作」與「偷偷摸魚」之間切換，並在老闆巡邏時及時裝忙。

## 本機遊玩

直接用瀏覽器開啟 `index.html` 即可，不需要安裝依賴或建置工具。

## 操作方式

- 使用「開始工作」與「偷偷摸魚」按鈕切換狀態。
- 也可以按空白鍵切換。
- 老闆靠近時，請在倒數結束前切回工作狀態。
- 撐到下班即可結算；最高分會保存在目前瀏覽器中。

## GitHub Pages 部署

專案已附上 `.github/workflows/pages.yml`。將此專案推送到 `main` 分支後，GitHub Actions 會部署靜態網站。

第一次部署前，請在 GitHub 專案的 **Settings → Pages → Build and deployment** 將 **Source** 設為 **GitHub Actions**。之後可在 **Actions** 頁面查看部署狀態與網站網址。
