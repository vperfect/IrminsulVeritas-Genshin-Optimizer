[readme.md](https://github.com/user-attachments/files/35483946/readme.md)
# IrminsulVeritas — Precision MILP Solver for Genshin (`Ver.7.2.1125`)

> 作者：**[@vperfect](https://github.com/vperfect)** / **Jing Xin INDUSTRIAL CO.** ｜ 官方發布與更新渠道：[https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer](https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer)

**IrminsulVeritas（世界樹之真理）** — 專為極致精準算計打造的《原神》7.2+ 多隊伍資源不重複自動配裝、配隊與實戰配軸精算工作室（Windows 單檔免安裝版）。

## 核心精算架構

- **嚴格帕累托支配剪枝（Pareto Dominance Pruning）**：同部位／同套裝／同主詞條下完整保留帕累托前沿，絕不誤刪卡充能、卡暴率的邊界神件。
- **四語介面即時切換**：內建 **繁體中文 / 简体中文 / 日本語 / English** 四種語言即時切換並自動記憶偏好。
- **「全域精算」雙階段全域 MILP ＋ 跨隊 2-Opt 單件互換精修**：HiGHS 混合整數線性規劃確保 1～3 隊武器與聖遺物 100% 不重複，再透過座標上升與跨隊單件互換逼近全域數學極值。
- **7.2 實戰機制與手法對齊**：完整實作至冬星超導、星擴散、月兆反應、米提亞精通雙吃與瓦列里 `E → Q → 長按重擊`（15 層攻斥指令）等實戰模型。
- **自動更新提示渠道**：啟動後背景靜默檢查 GitHub Releases 最新版本（具嚴格防回溯保護），有新版時主動提示。

## 下載與使用方式

1. 前往右側 **[Releases](https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/releases)** 下載最新單檔 `IrminsulVeritas_Ver.7.2.1125.exe`。
2. 雙擊執行即可載入您的 GOOD 格式 `.json` 檔案開始精算。

## 免責與版權聲明

- 本工具為玩家自製之**免費非營利第三方數值計算器**，與 **HoYoverse / Cognosphere Pte. Ltd.（米哈遊）** 無任何官方關聯；程式不含官方遊戲美術／音效／拆包資源，亦不讀寫遊戲記憶體。
- 原創演算法與程式碼之授權條款詳見 `LICENSE.txt`；內含之第三方開源套件授權聲明詳見 `THIRD_PARTY_NOTICES.txt`。
