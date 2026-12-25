# 期末存活戰

給大學生玩的繁體中文賽局理論小遊戲，手機與電腦都能玩，一輪約 5 分鐘。

- 分組報告：優勢策略、囚徒困境
- 猜數字：層級思考、納許均衡
- 倒垃圾：重複賽局、以牙還牙

玩家先做選擇，每關結束才揭曉理論。最後有策略人格與課堂討論題。

## 使用方式

網站只有一個 `index.html`，直接用瀏覽器開啟就能玩。
放上 GitHub Pages：Settings → Pages → Deploy from a branch → 選 `main` 與 `/ (root)`。

## 修改內容

分組報告的隊友在 `ONE`，虛擬同學第一次猜的數字在 `CLASS`，之後的調整倍率在 `MUL`，倒垃圾的週數在 `N`。計分規則在 `pay`。改了隊友、週數或計分，各關揭曉頁的說明文字與比較分數也要一起改。

## 資料與隱私

隊友、同學與室友皆為虛擬角色。進度只存在玩家自己的瀏覽器。玩家破關後自願留名時，名字和分數會送到排行榜（設定見 [thinking-games/leaderboard](https://github.com/amigogo333/thinking-games/tree/main/leaderboard)）。排行榜分數是三關總分除以滿分 48，再乘以 1000。字型由 Google Fonts 載入。
