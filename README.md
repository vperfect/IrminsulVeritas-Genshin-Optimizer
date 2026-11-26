# IrminsulVeritas — Precision MILP Solver for Genshin (`Ver.7.2.1125`)

<p align="center">
<a href="#繁體中文">繁體中文</a> ｜
<a href="#简体中文">简体中文</a> ｜
<a href="#日本語">日本語</a> ｜
<a href="#english">English</a>
</p>

> Author: [**@vperfect**](https://github.com/vperfect) / **Jing Xin INDUSTRIAL CO.**
>
> Official Repository & Releases: [https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer](https://www.google.com/search?q=https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer)

## 繁體中文

> 💡 **精準度提示**：未手動指定角色時，系統將依 Lv.103 單體木樁基準自動初篩配隊，無法涵蓋特定破盾／對群機制，且大角色池可能略過冷門特化陣容；建議至少鎖定核心主 C 或對策角色以達最高精準度。
>
> 🎯 **預設 DPS 木樁基準**：**Lv.103 單目標｜全元素與物理抗性 10%｜防禦 100%｜滿能量啟動（多輪穩態循環，充能不足自動折減）｜暴擊數學期望值**。
>
> 📮 **問題與數據誤差回報**：歡迎至 [GitHub Issues](https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/issues) 提交 Bug、木樁實測截圖或排軸建議（無需公開個人信箱）。

**IrminsulVeritas（世界樹之真理）** 是專為極致精準算計打造的《原神》7.2+ 多隊伍資源不重複自動配裝、配隊與實戰配軸精算工作室（Windows 單檔免安裝版）。

### 核心特色

* **四語介面即時切換**：內建繁體中文、简体中文、日本語、English 即時切換並自動記憶偏好。

* **嚴格多維帕累托支配剪枝（Pareto Dominance Pruning）**：同部位／同套裝／同主詞條下完整保留帕累托前沿，絕不誤刪卡充能、卡暴率的邊界神件。

* **「全域精算」雙階段 MILP ＋ 跨隊 2-Opt 單件互換精修**：採用 HiGHS 混合整數線性規劃確保 1～3 隊武器與聖遺物 100% 不重複，再透過座標上升與跨隊單件互換逼近全域數學極值。

* **7.2 實戰機制與左右對照報表**：完整實作至冬星超導、星擴散、月兆反應與最新角色實戰軸，下窗以「帳面基礎 -> 實戰滿拐」左右對照呈現。

* **內建自動更新提示**：啟動後背景靜默比對官方 GitHub Releases 最新版本（具嚴格防回溯保護），有新版時主動提示下載。

### 下載與使用

1. 前往右側 [**Releases**](https://www.google.com/search?q=https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/releases) 下載最新單檔 `IrminsulVeritas_Ver.7.2.1125.exe`。

2. 直接雙擊執行並載入您的 GOOD 格式 `.json` 檔案即可開始精算。

3. **Windows SmartScreen 提示說明**：因本免費工具未購買商業數位簽章，首次執行若出現藍色保護視窗，請點選 **「其他資訊」→「仍要執行」** 即可正常開啟。

### 免責與版權聲明

* 本工具為玩家自製之**免費非營利第三方數值計算器**，與 **HoYoverse / Cognosphere Pte. Ltd.（米哈遊）** 無任何官方關聯；程式不含官方遊戲圖片、立繪、模型、音效或拆包資源，亦不讀寫或修改遊戲記憶體。

* 軟體授權條款詳見 [LICENSE.txt](https://www.google.com/search?q=./LICENSE.txt)；第三方開源套件聲明詳見 [THIRD_PARTY_NOTICES.txt](https://www.google.com/search?q=./THIRD_PARTY_NOTICES.txt)。

## 简体中文

> 💡 **精准度提示**：未手动指定角色时，系统将依 Lv.103 单体木桩基准自动初筛配队，无法涵盖特定破盾／对群机制，且大角色池可能略过冷门特化阵容；建议至少锁定核心主 C 或对策角色以达最高精准度。
>
> 🎯 **默认 DPS 木桩基准**：**Lv.103 单目标｜全元素与物理抗性 10%｜防御 100%｜满能量启动（多轮稳态循环，充能不足自动折减）｜暴击数学期望值**。
>
> 📮 **问题与数据误差反馈**：欢迎前往 [GitHub Issues](https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/issues) 提交 Bug、木桩实测截图或排轴建议。

**IrminsulVeritas（世界树之真理）** 是专为极致精准算计打造的《原神》7.2+ 多队伍资源不重复自动配装、配队与实战排轴精算工作室（Windows 单文件免安装版）。

### 核心特色

* **四语界面即时切换**：内置繁体中文、简体中文、日语、English 即时切换并自动记忆偏好。

* **严格多维帕累托支配剪枝（Pareto Dominance Pruning）**：同部位／同套装／同主词条下完整保留帕累托前沿，绝不误删卡充能、卡暴率的边界神件。

* **「全域精算」两阶段 MILP ＋ 跨队 2-Opt 单件互换精修**：采用 HiGHS 混合整数线性规划确保 1～3 队武器与圣遗物 100% 不重复，再通过坐标上升与跨队单件互换逼近全域数学极值。

* **7.2 实战机制与左右对照报表**：完整实作至冬星超导、星扩散、月兆反应与最新角色实战轴，下窗以「账面基础 -> 实战满拐」左右对照呈现。

* **内置自动更新提示**：启动后后台静默比对官方 GitHub Releases 最新版本（具严格防回溯保护），有新版时主动提示下载。

### 下载与使用

1. 前往右侧 [**Releases**](https://www.google.com/search?q=https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/releases) 下载最新单文件 `IrminsulVeritas_Ver.7.2.1125.exe`。

2. 直接双击运行并载入您的 GOOD 格式 `.json` 文件即可开始精算。

3. **Windows SmartScreen 提示说明**：因本免费工具未购买商业数字签名，首次运行若出现蓝色保护弹窗，点击 **「更多信息」→「仍要运行」** 即可正常开启。

### 免责与版权声明

* 本工具为玩家自制的**免费非营利第三方数值计算器**，与 **HoYoverse / Cognosphere Pte. Ltd.（米哈游）** 无任何官方关联；程序不含官方游戏美术、音效或拆包资源，亦不读写或修改游戏内存。

* 软件授权条款详见 [LICENSE.txt](https://www.google.com/search?q=./LICENSE.txt)；第三方开源组件声明详见 [THIRD_PARTY_NOTICES.txt](https://www.google.com/search?q=./THIRD_PARTY_NOTICES.txt)。

## 日本語

> 💡 **精度に関するヒント**：キャラクター未指定時は Lv.103 単体基準で自動編成の一次抽出を行うため、特定の元素シールド破壊や対複数ギミックは反映されません。最高精度を得るには主力アタッカーまたは対策キャラの固定を推奨します。
>
> 🎯 **デフォルト DPS 基準（木人設定）**：**Lv.103 単体ターゲット｜全元素・物理耐性 10%｜防御 100%｜元素エネルギー満タン開始（複数ローテーション定常循環・チャージ不足は自動減衰）｜会心期待値**。
>
> 📮 **不具合・誤差報告・ご要望**：[GitHub Issues](https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/issues) よりお気軽にご報告ください。

**IrminsulVeritas** は、極限の計算精度を追求した『原神』7.2+ 対応のマルチ編成・装備重複なし自動最適化＆ローテーション火力精算スタジオ（Windows 単体実行ファイル・インストール不要）です。

### 主な特徴

* **4言語リアルタイム切替**：繁体字中国語・簡体字中国語・日本語・英語を即座に切り替え可能（設定自動保存）。

* **厳密パレート支配枝刈り（Pareto Dominance Pruning）**：同一部位・セット・メインOP内でパレート最適解を完全に保持し、元素チャージや会心率調整に不可欠な聖遺物を誤って除外しません。

* **「全体最適化」2段階 MILP ＋ 編成間 2-Opt 単体入替精修**：HiGHS 混合整数線形計画法により 1〜3 編成の武器・聖遺物の重複を完全に排除し、座標上昇法と編成間スワップで理論上限に迫ります。

* **7.2 実戦仕様＆左右対照レポート**：星超電導・星拡散・月兆反応など最新仕様に対応し、「素ステ -> 実戦フルバフ」を左右対照で一覧表示します。

* **自動アップデート通知**：起動時にバックグラウンドで公式 GitHub Releases を確認し（ダウングレード防止機能付き）、新版がある場合のみ通知します。

### ダウンロード・使い方

1. 右側の [**Releases**](https://www.google.com/search?q=https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/releases) から最新の `IrminsulVeritas_Ver.7.2.1125.exe` をダウンロードします。

2. ダブルクリックで起動し、GOOD 形式の `.json` ファイルを読み込んで最適化を実行してください。

3. **Windows SmartScreen について**：無料の個人開発ツールの為、初回起動時に保護警告が表示された場合は **「詳細情報」→「実行」** をクリックして起動してください。

### 免責事項・著作権

* 本ツールはファン制作の**無料・非営利の非公式計算ツール**であり、**HoYoverse / Cognosphere Pte. Ltd.** とは一切関係ありません。ゲーム内画像・音声・解析データは含まれておらず、ゲームメモリの読み書きも一切行いません。

* ライセンス条件は [LICENSE.txt](https://www.google.com/search?q=./LICENSE.txt)、使用しているオープンソース表記は [THIRD_PARTY_NOTICES.txt](https://www.google.com/search?q=./THIRD_PARTY_NOTICES.txt) をご参照ください。

## English

> 💡 **Precision Tip**: Leaving team slots blank triggers heuristic auto-teaming against a Lv.103 single-target dummy, which does not account for boss shields or AoE chambers and may skip niche teams in large rosters. Locking at least your core DPS is recommended for maximum accuracy.
>
> 🎯 **Default DPS Benchmark**: **Lv.103 Single Target | 10% All Elemental & Physical RES | 100% DEF | Full-Energy Start (Multi-Rotation Steady-State with ER Deficit Penalty) | Expected Crit Value**.
>
> 📮 **Feedback & Bug Reports**: Submit bugs, in-game dummy comparisons, or rotation suggestions via [GitHub Issues](https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/issues).

**IrminsulVeritas** is a precision-first multi-team disjoint build, team, and rotation solver for *Genshin Impact* 7.2+ (portable single-file Windows executable, no installation required).

### Key Features

* **Instant 4-Language UI**: Live switching between Traditional Chinese, Simplified Chinese, Japanese, and English with persistent preferences.

* **Strict Multi-Dimensional Pareto Dominance Pruning**: Preserves the complete Pareto frontier per `(slot, set, main stat)` so boundary pieces needed to hit exact ER% or CRIT thresholds are never discarded.

* **Two-Stage Global MILP + Cross-Team 2-Opt Swap Polish**: Powered by HiGHS MILP to guarantee zero duplicate weapons or artifacts across 1–3 teams, refined via coordinate ascent and cross-team 2-Opt piece swaps.

* **7.2 Combat Mechanics & Side-by-Side Comparison**: Models Star-Superconduct, Star-Swirl, Lunar reactions, and full team buff buses with clean `Base -> Buffed` side-by-side stat tables.

* **Built-in Anti-Rollback Update Notifier**: Silently checks GitHub Releases on startup and notifies you only when a strictly newer release is available.

### Download & Usage

1. Download the latest `IrminsulVeritas_Ver.7.2.1125.exe` from [**Releases**](https://www.google.com/search?q=https://github.com/vperfect/IrminsulVeritas-Genshin-Optimizer/releases).

2. Double-click to launch and load your GOOD-format `.json` inventory file.

3. **Windows SmartScreen Note**: Because this free tool is not commercially code-signed, Windows SmartScreen may show a warning on first launch—click **"More info" → "Run anyway"** to proceed.

### Disclaimer & License

* This Software is an independent, **free, non-commercial fan-made calculation tool** and is **NOT** affiliated with, endorsed by, or sponsored by **HoYoverse / Cognosphere Pte. Ltd.** It contains no official game art, audio, or extracted assets, and never reads or modifies game memory.

* See [LICENSE.txt](https://www.google.com/search?q=./LICENSE.txt) for proprietary software terms and [THIRD_PARTY_NOTICES.txt](https://www.google.com/search?q=./THIRD_PARTY_NOTICES.txt) for third-party open-source component licenses.
