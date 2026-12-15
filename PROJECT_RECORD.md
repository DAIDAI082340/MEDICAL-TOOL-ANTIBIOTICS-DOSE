# 臨床抗生素劑量與腎功能調整速查系統 - 專案紀錄 (Project Record)

---

## 1. 專案基本資訊 (Project Overview)

| 項目 | 內容 |
| :--- | :--- |
| **專案名稱** | 臨床抗生素劑量與腎功能調整速查系統 (Clinical Antibiotics Renal Dosing Assistant) |
| **專案代號** | `Antibiotics-Dose-Guide` |
| **建立日期** | 2026-09-15 |
| **基準參考指引** | 院內抗生素使用手冊 (修訂日期：民國 113 年 02 月 16 日 / `Antibiotics113-02-16.doc`) |
| **主要目標使用者** | 臨床醫師、感染科醫師、臨床藥師、護理師、專科護理師 (NP)、臨床實習醫學生與藥學生 |
| **運作環境** | 現代網頁瀏覽器 (Chrome, Edge, Safari, Firefox)、支援行動裝置 (RWD)、純前端離線運作 (Zero-dependency Web App) |

---

## 2. 專案背景與核心目標 (Background & Objectives)

### 2.1 背景說明
抗生素於臨床治療重症與各類感染症時極為關鍵，但絕大多數抗生素需依據病患之腎功能（如 eGFR 或 Creatinine Clearance, CrCl）及透析方式（血液透析 HD、腹膜透析 PD、連續性血液淨化 CRRT 等）進行劑量或給藥間隔調整。
傳統臨床常查閱紙本或長篇 Word/PDF 指引手冊，在急診、ICU、病房等緊湊節奏下，翻查不易、劑量換算耗時，容易增加用藥劑量計算誤差或延誤治療之風險。

### 2.2 核心目標
1. **秒級即時速查**：輸入藥名（學名、商品名、中英文或常用縮寫）即時過濾顯示。
2. **完整劑量分級**：清楚呈現 Stat / Loading dose、常規輕度 (eGFR > 50)、中度 (eGFR 10–50)、重度/透析 (eGFR < 10, HD, PD) 之建議劑量。
3. **整合臨床腎功能計算機**：內建 Cockcroft-Gault 與 CKD-EPI 公式，計算出病人數值後自動高亮 (Highlight) 對應之劑量區間。
4. **安全警示與臨床要點提醒**：清楚提示高風險項目（如神經毒性、耳腎毒性、TDM 血中濃度監測要求、透析後補充劑量）。
5. **單檔可攜與離線可用**：無需複雜後端環境即可在院內內網、病房電腦或個人手機離線流暢運作。

---

## 3. 現有資產盤點與技術現狀 (Existing Assets & Current Status)

### 3.1 現有檔案清單
| 檔案名稱 | 類型 | 檔案大小 | 說明與現狀評估 |
| :--- | :---: | :---: | :--- |
| `Antibiotics113-02-16.doc` | 原始文檔 | 約 575 KB | 基準臨床指引文件（113-02-16 修訂版），為各藥品劑量標準之依據來源。 |
| `抗生素劑量調整.html` | 原型網頁 | 約 27 KB | 單檔 HTML 原型，內嵌 9 大類、共 33 種抗生素資料陣列；具備基礎表格渲染、即時關鍵字搜尋、途徑切換與單藥預覽卡。 |
| `抗生素劑量調整.txt` | 代碼備份 | 約 25 KB | `抗生素劑量調整.html` 之純文字備份檔。 |

### 3.2 現有原型功能與待優化痛點
- **優勢**：
  - 單檔架構，直接開啟即可檢視。
  - 已整理 33 種常用抗生素核心欄位（Stat, >50, 10–50, <10, Notes）。
- **待改進與擴充項目 (Gap Analysis)**：
  1. **資料與程式碼耦合**：目前資料寫死於 HTML `<script>` 內的 JavaScript 陣列中，日後新增或維護藥物容易造成語法損壞，應抽離為標準 JSON 結構或外部獨立資料模組。
  2. **缺少臨床數值計算器**：尚未提供年齡、性別、體重、Scr 輸入之腎功能計算功能，無法一鍵定位病患適用劑量。
  3. **搜尋維度有限**：目前僅匹配單一文字搜尋，未支援學名（Generic name）、商品名（Brand name）、適應症或別名多維度聯想。
  4. **行動裝置體驗**：寬表格在手機垂直螢幕上需左右滑動，需強化行動端響應式卡片 (Responsive Card Layout) 顯示。
  5. **透析分型細緻度**：部分重症藥物於 HD、PD、CRRT (CVVH/CVVHD) 處置差異大，備註欄位需結構化整理。

---

## 4. 系統架構與技術選型 (System Architecture)

```mermaid
flowchart TD
    subgraph DataLayer [資料層 Data Layer]
        A1[原始指引 Antibiotics113-02-16.doc] --> A2[結構化資料庫 antibiotics_data.json / js]
        A2 --> A3[藥物類別、學名、商品名、途徑、劑量級距、警示標籤]
    end

    subgraph LogicLayer [邏輯計算層 Logic Layer]
        B1[多欄位即時過濾引擎]
        B2[腎功能計算模組: Cockcroft-Gault / CKD-EPI]
        B3[劑量區間動態比對與高亮定位器]
    end

    subgraph PresentationLayer [展示層 UI/UX Layer]
        C1[頂部搜尋欄與類別快選 Chips]
        C2[病患腎功能計算互動面板]
        C3[單藥重點檢視卡片 / 臨床備註警示]
        C4[自適應表格 / 行動端摺疊卡片視圖]
        C5[深淺護眼主題 / 列印友善排版]
    end

    A3 --> B1
    B2 --> B3
    B1 --> PresentationLayer
    B3 --> PresentationLayer
```

### 4.1 技術規範
- **前端技術**：HTML5, CSS3 (現代 CSS 變數 + Flexbox/Grid), 原生 JavaScript (ES6+，維持零第三方依賴、確保極速載入與最大相容性)。
- **部署模式**：
  - **單檔獨立模式 (Standalone HTML)**：方便打包成單一 `.html` 檔案寄送或放置於隨身碟、院內離線電腦直接雙擊使用。
  - **模組化開發模式 (Modular Source)**：將資料 `data/`、樣式 `css/`、邏輯 `js/` 分離，便於版本控制與維護。
- **儲存與快取**：支援 Web Storage (LocalStorage) 保存使用者常用喜好（如預設檢視模式、最後搜尋、計算機預設單位）。

---

## 5. 資料結構規範 (Data Schema Specification)

每筆抗生素資料預計遵循以下 JSON 規範：

```json
{
  "id": "vanco",
  "category": "Glycopeptides & Lipopeptides (糖肽類及抗革蘭氏陽性菌)",
  "genericName": "Vancomycin",
  "brandName": "Vancocin / 萬古黴素",
  "specs": "500mg/vial",
  "route": ["IV"],
  "statLoading": "25–30 mg/kg (重症) 或 500mg–1g (常規，滴注時間 > 1hr)",
  "dosing": {
    "normal": {
      "gfrRange": "> 50 mL/min",
      "dose": "1g Q12H 或 15–20 mg/kg Q8–12H",
      "level": "norm"
    },
    "moderate": {
      "gfrRange": "10–50 mL/min",
      "dose": "1g Q24H (或 1g Q48H，視 CrCl 動態調整)",
      "level": "mod"
    },
    "severe": {
      "gfrRange": "< 10 mL/min",
      "dose": "500mg Q48–72H 或依 TDM 濃度給予",
      "level": "sev"
    },
    "dialysis": {
      "hd": "透析後給予 500mg–1g (隨 HD 結束後補充)",
      "pd": "1g Q5–7D 或腹膜透析液內給藥",
      "crrt": "依 CRRT 流量監測調整"
    }
  },
  "monitoring": {
    "tdm": true,
    "targetTrough": "重症/肺炎/菌血症：15–20 μg/mL；一般感染：10–15 μg/mL",
    "toxicity": ["腎毒性 (Nephrotoxicity)", "紅人症候群 (Red Man Syndrome)", "耳毒性"]
  },
  "notes": "需常規監測 Trough level；快速滴注可能引發組織胺釋放 (Red man syndrome)，每次 1g 至少滴注 60–120 分鐘以上。",
  "tags": ["MRSA", "Gram-Positive", "TDM"]
}
```

---

## 6. 核心功能模組規劃 (Feature Modules)

### 模組 1：智慧搜尋與篩選 (Smart Search & Filtering)
- **模糊搜尋 (Fuzzy Match)**：支援藥品學名、商品名、中英別名、代號（如 `vanco`, `curam`, `tapi`, `cefepime`, `立汎黴素`）。
- **給藥途徑過濾 (Route Filtering)**：IV (針劑)、PO (口服)、Inh (吸入劑)。
- **類別篩選 (Category Tabs/Chips)**：快速切換 Penicillins, Cephalosporins, Carbapenems, Fluoroquinolones 等各大類。

### 模組 2：臨床腎功能即時計算機 (Renal Function Calculator)
- **Cockcroft-Gault 公式 (CrCl)**：
  $$\text{CrCl (男)} = \frac{(140 - \text{年齡}) \times \text{體重 (kg)}}{72 \times \text{血清肌酸酐 Scr (mg/dL)}}$$
  $$\text{CrCl (女)} = \text{CrCl (男)} \times 0.85$$
- **理想體重 (IBW) 修正選項**：病患體重過重或肥胖時提供 Adjusted Body Weight (ABW) 換算切換。
- **動態聯動標記**：當輸入病人 Scr 換算出數值（例如 28 mL/min），系統即自動在所有藥品表格中將「中度 (10–50)」欄位高亮標記，減少視覺比對負擔。

### 模組 3：高風險與臨床注意事項標記 (Clinical Safety Badges)
- **毒性與監測警示**：以不同色系 Badge 標明（紅色：需 TDM 血中濃度監測；橘色：具神經毒性或蓄積風險；藍色：透析後需額外補給劑量）。
- **免調整標籤**：主要由肝臟代謝（如 Ceftriaxone, Oxacillin, Moxifloxacin, Tigecycline），標註「肝臟代謝／不需依腎功能調整」，避免臨床過度減量導致療效不足。

### 模組 4：雙視圖切換與行動體驗 (Responsive UI / View Switching)
- **完整表格視圖 (Desktop Table View)**：適合護理站大螢幕、病房工作台電腦。
- **行動卡片視圖 (Mobile Card View)**：適合查房手機瀏覽，直式排列劑量階層與按鈕展開。
- **列印友善模式 (Print Mode)**：針對特定抗生素或全分類產生乾淨、無工具列的列印格式。

---

## 7. 專案開發時程與里程碑 (Roadmap & Milestones)

| 階段 | 里程碑目標 | 主要任務 | 狀態 |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **專案建立與資料盤點** | • 建立專案紀錄 (`PROJECT_RECORD.md`) 與說明文件 (`README.md`)<br>• 解析現有資產與 33 筆藥品資料完整性 | **已完成 (當前)** |
| **Phase 2** | **資料結構化與模組抽離** | • 將藥品資料標準化為獨立 JSON/JS 模組 (`antibiotics_data.js`)<br>• 擴充與校驗學名、商品名、中英別名與 TDM 監測標準 | **待進行** |
| **Phase 3** | **腎功能計算機與動態聯動** | • 實作 Cockcroft-Gault CrCl 與 eGFR 即時計算機<br>• 實作即時計算結果與藥品劑量級距的高亮連動 | **待進行** |
| **Phase 4** | **UI/UX 現代化與行動端優化** | • 升級現代化清爽醫療介面 (RWD、卡片式/表格切換、護眼配色)<br>• 新增快速複製劑量處方文字功能 (便於臨床貼入醫囑或紀錄) | **待進行** |
| **Phase 5** | **離線支援、驗證與交付** | • 整合為單檔發行版與模組版雙軌發布<br>• 跨瀏覽器與各尺寸螢幕檢驗，臨床數據最終校對確認 | **待進行** |

---

## 8. 醫療免責聲明與校對指針 (Clinical Disclaimer & Review Guideline)

> [!WARNING]
> **臨床使用注意事項 (Disclaimer)**：
> 1. 本系統僅供臨床醫護專業人員參考與教學輔助之用，非唯一決策依據。
> 2. 實際臨床用藥應考量病患整體臨床狀況（如感染嚴重度、敗血性休克、容積過負荷、肝腎合併衰竭、肥胖等）及各院區最新抗生素委員會/藥委會指引。
> 3. 特殊族群（如重度敗血症初始復甦階段）常需給予常規全額 Loading Dose，切勿因腎功能不良而延誤或縮減首劑劑量。

---

## 9. 變更紀錄 (Changelog)

- **v0.6.4 (2026-09-23)**:
  - **升級 App Logo 為「門診速查 100% 滿框厚金屬勳章版 (Full-Bleed Thick Gold Bezel)」**：
    - 精準對齊門診速查在手機上的滿版滿框規格（`X=98, Y=98, W=860, H=860` 縮放至 1024×1024），去除外圍多餘和紙留白，讓寬達 78px 的 3D 厚金屬立體外框直接貼齊 App 畫布四邊。
    - 手機系統圓角遮罩直接落在厚金屬外殼上，達成與門診速查完全 100% 一模一樣的「滿框厚金屬勳章高級感」。
    - 全面更新標準多尺寸圖示資產：
      - `assets/icons/app-logo.png` (1024×1024)
      - `assets/icons/icon-512.png` (512×512)
      - `assets/icons/icon-192.png` (192×192)
      - `assets/icons/apple-touch-icon.png` (180×180)
      - `assets/icons/favicon-64.png` (64×64)
      - `assets/icons/favicon-32.png` (32×32)
      - `favicon.png` (1024×1024)
  - **Service Worker 快取版本升級 (`v0.6.4`)**：
    - `sw.js` 的 `CACHE_NAME` 升級為 `'antibiotics-dose-v0.6.4'`，確保手機端即時清理舊圖示快取。

- **v0.6.3 (2026-09-23)**:
  - **升級 App Logo 為「門診速查 100% 同款厚金屬浮雕勳章框（雙生系列款）」**：
    - 依使用者對照截圖指示，將門診速查標竿款之 **3D 厚金屬立體雙倒角外框（寬達 78px）、深邃懸浮陰影（Drop Shadow）與外圍和紙底座**，與抗生素劑量立體圖騰（細菌微粒＋針筒＋草脈）進行精準融合。
    - 徹底解決前版「細金邊死貼切齊邊緣」導致在手機桌面上顯得平扁之問題，達成手機桌面多 App 間 100% 和諧一致之厚重金屬勳章高級質感。
    - 全面更新標準多尺寸圖示資產：
      - `assets/icons/app-logo.png` (1024×1024)
      - `assets/icons/icon-512.png` (512×512)
      - `assets/icons/icon-192.png` (192×192)
      - `assets/icons/apple-touch-icon.png` (180×180)
      - `assets/icons/favicon-64.png` (64×64)
      - `assets/icons/favicon-32.png` (32×32)
      - `favicon.png` (1024×1024)
  - **Service Worker 快取版本升級 (`v0.6.3`)**：
    - `sw.js` 的 `CACHE_NAME` 升級為 `'antibiotics-dose-v0.6.3'`，自動觸發手機 PWA 與桌面瀏覽器清理舊圖示快取，立即生效呈現全新同款厚金邊圖標。

- **v0.6.2 (2026-09-23)**:
  - **正式啟用 1024px 超高清「文青紙感極簡線性圖標風（微浮雕金屬拉絲金框）」App Logo**：
    - 採用使用者最新確認之微浮雕拉絲金框款式，由 1024×1024 原圖無損裁切（徹底去除外圍多餘白邊，拉絲金框飽滿填滿）。
    - 融合四大核心美學：微浮雕斜角立體感、湖水綠青色針筒與微菌、右下角草木生機「卉」字書法嫩芽、溫潤手作和紙底紋。
    - 全面更新標準多尺寸圖示資產：
      - `assets/icons/app-logo.png` (1024×1024)
      - `assets/icons/icon-512.png` (512×512)
      - `assets/icons/icon-192.png` (192×192)
      - `assets/icons/apple-touch-icon.png` (180×180)
      - `assets/icons/favicon-64.png` (64×64)
      - `assets/icons/favicon-32.png` (32×32)
      - `favicon.png` (1024×1024)
  - **Service Worker 快取版本升級 (`v0.6.2`)**：
    - `sw.js` 的 `CACHE_NAME` 升級為 `'antibiotics-dose-v0.6.2'`，自動觸發手機 PWA 與桌面瀏覽器清理舊圖示快取，立即生效呈現全新超高清圖標。

- **v0.6.0 (2026-09-23)**:
  - **正式轉製為可安裝之手機 App (Progressive Web App - PWA)**：
    - 配置標準 `manifest.webmanifest` 與相容性 `manifest.json`，支援 iPhone (iOS) 與 Android (安卓) 一鍵安裝至手機主畫面。
    - 啟動模式設定為 `standalone`（全螢幕原生 App 姿態啟動，徹底隱藏瀏覽器網址列、上下導航欄與分頁標籤）。
    - 支援 iOS 頂部狀態列同色沉浸與底部安全區域適配 (`viewport-fit=cover`)。
  - **全套高質感 App 專屬 Logo 打造（方案二：超級細菌・典雅針筒手杖・肚印「抗」字）**：
    - 依使用者上傳之 5 張照片靈感精煉轉化，打造專屬醫療識別 Logo。
    - 結合紅披風綠色超級細菌、三環握把發光青藍針筒手杖（象徵 IV/IM 針劑）、藍白 ANTIBIOTIC 膠囊與刻度藥錠（象徵 PO 口服），以及肚前圓潤浮雕繁體中文字**「抗」**。
    - 產出標準全解析度圖示陣列：`icon-192.png` (Android 標準)、`icon-512.png` (Android 高清與啟動畫面)、`apple-touch-icon.png` (iOS 專用高解析圓角圖示)、`favicon.png`。
  - **100% 離線運行快取引擎 (`sw.js` Service Worker)**：
    - 採 Network-First with Offline Cache Fallback 快取策略：有網路時自動靜默檢查 GitHub Pages 最新劑量資料；無網路時（醫院地下室、手術室、ICU）毫秒級自快取秒開秒查，51 項藥物與搜尋功能完全不受網路斷線影響。
  - **標題列整合專屬 App Logo 與「📲 安裝 App」互動引導**：
    - 系統頂部 `<h1>` 標題旁直接嵌合專屬 App Logo 微徽章。
    - 右側設置「📲 安裝 App」按鈕，點擊跳出 iPhone（Safari 分享 ➔ 加入主畫面）與 Android（Chrome 安裝應用程式）之圖文步驟；支援原生 `beforeinstallprompt` 一鍵安裝。
    - 系統運行於獨立 App 模式時，智慧自動標記為「✅ 離線 App 已就緒」。
  - **匯出結構化試算表資料庫**：
    - 產出標準 UTF-8 BOM 編碼之 `抗生素處方劑量總表.csv`，方便臨床藥師於 Google Sheets / Excel 中整批核校劑量並一鍵同步。

- **v0.5.9 (2026-09-18)**:
  - **表格列上下間距拉開（增加舒適呼吸感）**：
    - 主表格單元格 `td` 上下 padding 由 `8px` 拉開至 **`13px 18px`**，行高由約 38px 增至 50px，點擊目標更充裕，整體視覺舒暢大器。
    - 表頭 `th` 同步拉開至 **`13px 18px`**（字體 `1.0rem`），類別列微調至 **`10px 18px`**，各行次不再緊貼壓迫。
  - **品項規格與途徑欄寬比例黃金平衡（68% : 32%）**：
    - 解決原先 `82% : 18%`（4.5:1）比例懸殊問題，將「抗生素品項：商品名（學名） 規格」與「途徑」微調為 **`68% : 32%`**（約 2.1:1）。
    - 右側途徑標籤適度向內收攏，左右均衡對稱，消弭大段無意義空白。
  - **手機版防跑版保護（「只要手機排版不要跑掉就好」）**：
    - 手機尺寸（390px 寬度）下，`68%`（~250px）完美容納長藥名，`32%`（~120px）完美置中擺放途徑標籤。
    - 手機版 `td` 專屬設定 `11px 12px`，手持觸控舒適，100% 不跑版、不產生橫向滾動。

- **v0.5.8 (2026-09-18)**:
  - **抗生素主表格精簡為 2 欄（品項 + 途徑）**：
    - 依使用者指示與截圖，主表格僅保留「**抗生素品項：商品名（學名） 規格**」（`82%`）與「**途徑**」（`18%`）兩大核心欄位。
    - 四大劑量分級（Stat, >50, 10-50, <10）與完整臨床備註全面交由下方卡片以大字體精準呈現，免除上方重複渲染。
    - 上方表格高度大幅釋放（單藥鎖定時僅高約 42px），騰出超過 250px 垂直可視空間，徹底消滅水平滾動條。
  - **手機版搜尋列恢復向下自然折行（告別往右滑）**：
    - 在行動端 `@media (max-width: 768px)` 中精確設定 `.search-panel { flex-wrap: wrap !important; }`。
    - 搜尋輸入框、商品名選單、學名選單、全部分類選單與途徑按鈕群全面支援自然向下堆疊（`flex: 1 1 100%`）。
    - 手機直式瀏覽完全回復歷史版本的順暢體驗，單手即可向下滾動操作，徹底告別水平向右滑動。
  - **下方臨床備註超長字數「完整顯示保證」**：
    - 針對 `Zavicefta` 等十餘行極長備註，於下方卡片臨床備註框配置自適應高度與 `max-height: 240px; overflow-y: auto;`。
    - 配合外層容器 `overflow-y: auto` 溢出保護，確保任何螢幕尺寸下所有備註文字 100% 完整可讀，絕不被視窗底緣截斷。

- **v0.5.7 (2026-09-18)**:
  - **消除單藥選定後主表格與精選卡片之間過大空白（緊湊連動）**：
    - 當單一藥品被選中鎖定（`selectedDrugName` 存在）時，主表格容器動態切換為 `.table-responsive.is-shrink { flex: 0 0 auto; }`，高度自適應緊貼 1 行藥品高度（約 115px）。
    - 下方的「單藥精選卡片」直接緊接在表格下方（間距僅 `10px`），徹底消除原先約 300px 的巨大空白區域，整體感緊湊清晰。
    - 點選「↺ 顯示全部」時，表格容器恢復 `flex: 1` 滿版高度，支援全部 51 種抗生素順暢垂直滾動。
  - **搜尋工具列各格子微調緊湊化（100% 單行不折行）**：
    - 搜尋輸入框縮小為 `min-width: 145px; max-width: 230px`，placeholder 簡化為 `搜尋藥名、學名或代碼（如 cefin, vanco 等）...`。
    - 依商品名與依學名選單調整為 `min-width: 130px`。
    - 全部分類選單依指示縮小為 `min-width: 115px`（`.select-cat`）。
    - 途徑按鈕微調為 `height: 33px; padding: 3px 9px;`，工具列 `gap: 6px; flex-wrap: nowrap;`，確保各種螢幕尺寸下 100% 單行展現，文字不截斷。
  - **維持 7 欄歷史黃金比例，徹底杜絕水平與垂直捲軸**：
    - 7 大欄位百分比完全維持歷史標準：`22%, 7%, 14%, 15%, 17%, 15%, 20%`。
    - 微調各欄最小寬度限制（品項 `165px`、劑量 `125px`、備註 `195px`），在 `1480px` 置中容器下杜絕水平捲軸；單藥鎖定時一屏完整展現，杜絕垂直捲軸。

- **v0.5.6 (2026-09-18)**:
  - **搜尋控制列順序優化（商品名與學名往前挪、全部分類放最後）**：
    - 調整搜尋工具列（`search-panel`）控制元件順序，依臨床高頻操作動線重構：
      1. `🔍 關鍵字搜尋框` (`searchInput`)
      2. `-- 依商品名 (A–Z 依序排列) --` (`brandSelect`) ⬆️
      3. `-- 依學名 (A–Z 依序排列) --` (`genericSelect`) ⬆️
      4. `-- 全部分類 (9 大類) --` (`categorySelect`) ⬇️（置於下拉選單最後）
      5. 途徑切換按鈕群（全部途徑 / IV 針劑 / PO 口服 / ↺ 顯示全部）
    - 鍵盤焦點與游標路徑更短，進入畫面即可直接打字或由左至右挑選商品名與學名。

- **v0.5.5 (2026-09-18)**:
  - **上下佈局對調（主表格置頂、單藥卡片置底）**：
    - 將原本固定於搜尋工具列正下方的單藥精選卡片（`featuredCard`）移至主表格（`mainTable`）正下方。
    - 主表格與狀態列直接緊接在搜尋面板下方，點選藥品後，在主表格下方浮現對應之劑量精選方塊與臨床備註，符合臨床優先綜覽完整表格、下方聚焦單一藥物的操作直覺。
  - **全部抗生素品項拆分為「依商品名」與「依學名」雙下拉選單**：
    - 原單一下拉選單 `-- 全部抗生素品項 (A–Z 依序排列) --` 拆解升級為：
      1. **依商品名 (A–Z 依序排列)** (`brandSelect`)：以院內現行在用商品名排序（如 `Cefin（Ceftriaxone） 500mg`、`Mepenem（Meropenem） 1g`）。
      2. **依學名 (A–Z 依序排列)** (`genericSelect`)：以國際學名排序，顯示格式為 `學名（商品名） 規格`（如 `Ceftriaxone（Cefin） 500mg`、`Meropenem（Mepenem） 1g`）。
    - 雙選單具備完整雙向聯動：選擇任一選單皆自動同步另一個選單，並連動表格單一鎖定與底端精選卡片更新；點選表格任一藥品亦同步設定兩大選單。
  - **延續並保持 v0.5.4 歷史黃金比例**：
    - 主表格 7 大欄位維持 `22%, 7%, 14%, 15%, 17%, 15%, 20%` 比例，置中 `max-width: 1480px`，完全無水平滾動條。

- **v0.5.4 (2026-09-17)**:
  - **100% 精準還原歷史黃金比例 (Exact Historical Proportions Restoration - Commit `cf97497`)**：
    - 依據使用者桌面截圖，從 Git 歷史中精準提取 Commit `cf97497` (v0.5.0) 的全部欄寬與 CSS 數值進行 1:1 還原。
    - 主表格 7 欄位百分比完全對齊歷史原始設定：
      - 抗生素品項：`22%`（`min-width: 185px`）
      - 途徑：`7%`
      - Stat / Loading Dose：`14%`（`min-width: 140px`）
      - eGFR > 50：`15%`（`min-width: 140px`）
      - eGFR 10–50：`17%`（`min-width: 140px`）
      - eGFR < 10：`15%`（`min-width: 140px`）
      - 臨床備註 (Notes)：`20%`（`min-width: 230px`）
    - 表頭樣式還原 `white-space: nowrap`，確保標題文字整齊筆直。
    - 搭配已簡化的表頭標題，在 1480px 置中容器下完美開展，無任何水平捲軸，視覺比例與截圖 100% 一致。

- **v0.5.3 (2026-09-17)**:
  - **精準還原置中卡片視覺佈局 (Centered Elegant Dashboard Layout)**：
    - 依使用者上傳之參考標準畫面，將容器恢復為經典置中格局（`max-width: 1480px; margin: 0 auto;`），兩側保留優雅舒緩的背景留白，不再貼齊螢幕滿版。
    - 表格恢復大字體與易讀規格：品項名稱 `1.04rem`、各劑量區間 `0.98rem`、備註 `0.93rem`。
    - 單元格 padding 與內部間距恢復原有高呼吸感（`10px 12px`）。
  - **7 欄位自然延展且零水平滾動條 (Natural Fit Zero-Scroll Table)**：
    - 主表格 7 大欄位百分比採用精細平衡比例（`20% + 5% + 12% + 14% + 15% + 14% + 20% = 100%`）。
    - 配合已去除冗長字串之簡潔表頭，在 1480px 置中視野下自然展開，右側「臨床備註」完全呈現且完全不出現水平滾動條。

- **v0.5.2 (2026-09-17)**:
  - **表頭與頂部單藥卡片透析標籤精簡化 (Header & Card Cleanliness)**：
    - 主表格第 6 欄表頭：移除 `※ QD/Q2D/Q48H/Q2–3D (HD：HD透析後給藥或QN、HS)`，僅保留核心欄名 `eGFR < 10 mL/min/1.73m2 (重度/HD/PD)`。
    - 頂部單藥精選卡第 4 格：移除標題中的 `(HD：HD透析後給藥或QN、HS)`，僅保留 `eGFR < 10 mL/min/1.73m2 (重度/HD/PD)`。
  - **藥品重度透析標註文字微調 (`HD：透析後給藥或QN、HS`)**：
    - 全藥品資料庫中所有重度欄位的 `(HD：HD透析後給藥或QN、HS)` 全面修訂為 **`(HD：透析後給藥或QN、HS)`**（去除重複的 `HD`，文義更加通順專業）。
  - **自適應排版與消滅水平捲軸 (Zero Horizontal Scroll - Full Screen Fit)**：
    - `.container` 容器全面改為寬度自適應（`width: 100%; max-width: 100%`），充分運用各螢幕橫向空間。
    - 主表格 7 大欄位百分比重新配置，總和嚴格等於 100%（`18% + 5% + 11% + 13% + 14% + 15% + 24% = 100%`）。
    - 啟用 `table-layout: fixed; width: 100%` 搭配 `word-break: break-word`，並將單元格 padding 由 `10px 12px` 微調為 `8px 6px`。
    - 移除單元格硬性 `min-width`，桌面解析度下徹底消除水平滾動條，所有資料及右側備註欄位於同一畫面完整呈現。

- **v0.5.1 (2026-09-17)**:
  - **抗生素品項顯示格式規格外置 (Refined Display Format: `商品名（學名） 規格`)**：
    - 全面微調全系統品項名稱顯示格式為：**`商品名（學名） 規格`**（規格置於括號外，例如：`Cefin（Ceftriaxone） 500mg`、`Tatumcef（Ceftazidime） 1g`、`SABS（Metronidazole） 500mg`）。
    - 表格表頭相應修訂為「**抗生素品項：商品名（學名） 規格**」。
  - **Sintum / Tatumcef 狀態與劑量更新**：
    - `Sintum` 標記為暫停用藥 (`inactive`)，現行用藥只保留 `Tatumcef` (`active`)，畫面預設僅呈現 `Tatumcef（Ceftazidime） 1g`，搜尋 `Sintum` 仍可快速定位。
    - 其重度腎功能 (`eGFR < 10 mL/min/1.73m2`) 劑量修訂為：`1g QD\n(HD：HD透析後給藥或QN、HS)`。
  - **Metronidazole 針劑與口服分開呈現（劑量純化無 PO 字眼）**：
    - 將 Metronidazole 拆分為兩筆獨立品項：
      1. 針劑：`SABS（Metronidazole） 500mg` [IV]（院內碼 `ANEI05`，常規 `500mg Q6H`、重度 `500mg Q12H`）。
      2. 口服：`Tolizole（Metronidazole） 250mg` [PO]（院內碼 `ANEO08`，常規與中度 `500mg TID`、重度 `250mg TID 或 500mg BID`）。
    - 依指示劑量欄位內**完全不呈現 `PO` 字眼**（由途徑藍色標籤清楚表達），大幅提升視覺乾淨度。
  - **新增口服 Vancomycin 125mg（全階層劑量一致且無 PO 字眼）**：
    - 正式新增口服品項：`Vancover（Vancomycin） 125mg` [PO]（院內碼 `VANO00`），專用於治療困難梭菌偽膜性腸炎 (CDI)。
    - 各階層腎功能劑量皆設定為 `125mg QID`（全階層劑量一致且不帶 `PO` 字眼）。
    - 原針劑保留為：`Vanlyo（Vancomycin） 500mg` [IV]。
  - **全藥品重度腎功能 HD 標註格式精準統一**：
    - 凡重度欄位頻率為 `QD`, `Q2D`, `Q48H`, `Q2-3D`, `Q3D` 之品項，備註格式全面精準統一為：
      👉 **`(HD：HD透析後給藥或QN、HS)`**
    - 頂部單藥卡片與表格重度表頭同步醒目標示「(HD：HD透析後給藥或QN、HS)」。
  - **Colistin 途徑大寫規範化 (`IV/INH`)**：
    - 途徑由 `IV/Inh` 統一改為大寫 **`IV/INH`**，並啟用複合式紫色 Route Badge。
    - 內文及備註中所有 `(inh)` 一律改為標準大寫 **`(INH)`**。

- **v0.5.0 (2026-09-17)**:
  - **學名與商品名架構完整解耦 (Generic vs. Brand Name Decoupling Architecture)**：
    - 依據臨床實際換藥採購情境，將抗生素資料結構徹底解耦：學名 (`genericName`) 固定、劑量與 eGFR 調整邏輯以學名為核心；商品名 (`brands`) 改為獨立陣列管理。
    - 支援 `active` / `inactive` 狀態標籤：現行招標用藥設為 `active`，歷史或舊廠牌設為 `inactive` 保存歷史紀錄；未來更換新商品名時直接追加並切換狀態即可，不影響核心計算。
  - **對齊衛生福利部彰化醫院最新總表（1150908 版）**：
    - 全面核對並同步彰化醫院最新抗生素清單（包含 79 項品項對應關係），收錄各品項最新現用商品名、院內代碼（如 ROCI17, PIPI07, AMPI21 等）與藥廠廠牌。
  - **品項顯示名稱去數字與劑型純化 (Clean Brand Names)**：
    - 嚴格遵守去數字與劑型規範：商品名不再出現劑型後綴（如 `Inj.`, `tab.`, `cap.`, `Susp.`）或規格數字（如 `500`, `1000`, `3000`, `2.25` 等）。例如：`Gentamycin Inj.` 純化為 `Gentamycin`、`Mepenem 500 / 1000` 純化為 `Mepenem`、`Cefin 500` 純化為 `Cefin`、`Sulampi 3000` 純化為 `Sulampi`。
  - **統一標準顯示格式**：
    - 統一為：**`商品名（學名 規格）`**（全形括號，例如：`Cefin（Ceftriaxone 500mg）`、`Mepenem（Meropenem 1g）`、`Curam（Amoxicillin/Clavulanate 500/125mg）`）。
  - **簡潔畫面原則 (Clean UI & Multi-dimensional Search Index)**：
    - 依使用者明確指示，畫面保持最簡潔舒適風格：院內代碼、藥廠廠牌、懷孕安全危險性級數**不在畫面上呈現**。
    - 院內代碼、廠牌、歷史商品名皆納入後台高維度搜尋索引 (`searchIndex`)，臨床使用者無論輸入院內碼（如 `ROCI17`）、學名（如 `Ceftriaxone`）、現行商品名（如 `Cefin`）或舊商品名（如 `Rocephin`、`Sintrix`）皆可直接秒級精準檢索。

- **v0.4.2 (2026-09-17)**:
  - **版面上方與整體字體適度放大 (Layout & Font Readability Enhancement)**：
    - 上方固定區塊（Header、搜尋工具列、選定藥物精選卡、狀態欄）適度放寬間距與高度，提供更舒適的閱讀與操作呼吸感。
    - 全面放大整體文字字級：標題 (`1.35rem`)、搜尋輸入框與下拉選單 (`1.0rem` / `0.96rem`)、四大劑量方塊文字與數值 (`0.88rem` / `1.15rem`)、備註文字 (`0.95rem`)。
    - 下方主資料庫表格表頭、品項名稱、途徑標籤、各 eGFR 區間劑量及備註全面放大，顯著提升長者或高壓臨床情境下的易讀性與點擊辨識率。
  - **防瀏覽器快取設定 (Anti-cache Meta Tags)**：
    - 於 `<head>` 區塊增設 `Cache-Control: no-cache, no-store, must-revalidate`、`Pragma: no-cache`、`Expires: 0`，防止瀏覽器讀取過期本機快取以確保即時顯示最新劑量與單位。

- **v0.4.1 (2026-09-16)**:
  - **單位顯示微調**：依使用者回饋將 eGFR 單位由 `mL/min/1.73^2` 優化修訂為標準格式 **`mL/min/1.73m2`**。
  - **藥名別名擴充 (Ceftriaxone = Cefin)**：
    - 將第三代頭孢菌素 **Ceftriaxone** 正式增列常見院內商品名 **Cefin (賽芬)**，命名更新為 `Ceftriaxone / Cefin / Sintrix 500mg (3rd gen)`。
    - 支援直接輸入 `Cefin` 或 `Ceftriaxone` 快速聯想過濾。

- **v0.4.0 (2026-09-16)**:
  - **版面比例優化與獨立滾動 (Fixed Top + Scrollable Table)**：
    - 將「抗生素品項」以上區塊（Banner、搜尋工具列、單藥卡片、狀態欄）大幅緊湊化收合，提升下方表格可視面積逾 50%。
    - 上方區塊固定不動 (`flex-shrink: 0`)，下方表格容器獨立啟用垂直滾動 (`overflow-y: auto`)。
    - 表格欄位表頭啟用 `position: sticky; top: 0`，向下捲動瀏覽時表頭永久釘選置頂。
  - **選定藥物即時單一聚焦 (Selected Drug Isolation)**：
    - 下拉選單選定或點擊表格品項後，下方表格**僅留取呈現該選定藥物**，免除於全列表中翻找之負擔。
    - 點選「↺ 顯示全部」即可一鍵還原完整藥品清單。
  - **新增藥物分類下拉式選單 (Category Filter Dropdown)**：
    - 工具列新增 9 大類抗生素分類快選，支援即時過濾表格及聯動收窄藥物品項下拉選單。
  - **eGFR 單位標準化與大小寫修正**：
    - 全面將腎功能單位由 `mL/min` 升級修訂為 `mL/min/1.73^2`。
    - 移除上方單藥卡片之強迫大寫 (`text-transform: uppercase`)，規範顯示為 `Stat / Loading Dose`、`eGFR > 50 mL/min/1.73^2`。
  - **Daptomycin 劑量調整**：
    - 依臨床醫囑修訂 **Daptomycin (Cubicin)** 常規劑量為 **6–10 mg/kg**（重症菌血症/心內膜炎 8–10 mg/kg，洗腎維持 6–10 mg/kg Q48H）。

- **v0.3.0 (2026-09-16)**:
  - **新增品項 - Daptomycin 500mg (Cubicin / 達托黴素)**：
    - 常規劑量 4–6 mg/kg QD，洗腎病患 Q48H 給藥。
    - 臨床監測：每 3–5 天追蹤 Blood Culture (B/C)；每 7 天監測 CPK。
    - 重要禁忌：不可用於治療肺炎。
  - **新增品項 - Xocova 125mg (Ensitrelvir / 恩賽特韋)**：
    - COVID-19 口服 3CL 蛋白酶抑制劑，Day 1 給 375mg，Day 2–5 給 125mg QD。
  - **搜尋與下拉選單雙向同步互動 (Bidirectional Sync)**：
    - 表格點選互動、搜尋即時過濾、A–Z 下拉排序。
    - 新增「↺ 顯示全部」重置按鈕與單藥卡片關閉按鈕。
    - 正則表達式跳脫防護 `escapeRegExp`。

- **v0.2.0 (2026-09-16)**:
  - 建立還原備份標籤：`v0.1.0-before-notes-enrichment`（隨時可無損還原至初始狀態）。
  - 全面豐富 33 種抗生素臨床備註（補齊空白備註，加入神經毒性、黑框警示、透析洗出率與補充時機、滴注時間、金屬離子螯合等臨床重點）。
  - 依臨床指引圖表更新 **Zavicefta 2g/0.5g**：加入標準調配法、100mL 輸注 120 分鐘規範，及腎功能減量專用抽取體積（抽 6.0 mL = 1000/250mg、抽 4.5 mL = 750/187.5mg）。
  - 新增抗病毒藥物 **Veklury 100mg (Remdesivir / 瑞德西韋) [院內碼: VEKI99]**：收錄完整 Day 1–5 劑量階層、IV Pump 輸注速率（75mL/hr 與 150mL/hr）及 Dexamethasone/Pane 共處方指引。
  - 品項總數由 33 種擴充至 34 種。

- **v0.1.0 (2026-09-15)**:
  - 專案正式建立。
  - 完成現有代碼 `抗生素劑量調整.html` 與原始文檔盤點。
  - 完成 `PROJECT_RECORD.md` 規格書與專案紀錄初版編製。
  - 完成 `index.html` 建立（符合 GitHub Pages 預設首頁規範，開箱即用）。
  - 配置 `.gitignore` 排除 Office 暫存檔、Windows 縮圖與臨時日誌。
  - 完成 Git 本地初始化與初始版本提交 (`main` 分支)。
  - 成功推送至遠端倉庫：`https://github.com/DAIDAI082340/MEDICAL-TOOL-ANTIBIOTICS-DOSE.git`。
  - 成功透過 GitHub Pages API 自動啟用並完成部署，正式上線運作。
  - 線上速查系統網址：`https://daidai082340.github.io/MEDICAL-TOOL-ANTIBIOTICS-DOSE/`。

---

## 8. 品牌視覺與圖標設計規範 (Brand & Icon Design Guidelines)

### 8.1 設計風格定調
* **風格名稱**：**文青紙感極簡線性圖標風（Minimalist Line Art Badge with Paper Texture）**
* **設計理念**：以簡約流暢的線條結合手作紙質的人文溫度，中和醫療題材的生硬冷峻，呈現專業、平靜與治癒的視覺感受。

### 8.2 四大核心視覺特徵
1. **極簡線性圖標（Minimalist Line Art / Iconography）**：
   - 以簡約流暢的粗線條與實心剪影呈現核心元素（細菌／病毒微粒、注射針筒、右下角的植物線條標記），造形結構乾淨易讀。
2. **圓角徽章佈局（Rounded Square Badge）**：
   - 外層以圓潤的粗外框收納主體，具備 App Icon、印章徽章或臨床指示圖樣的規格感。
3. **大地與醫療專業配色（Muted Earthy & Teal Palette）**：
   - **主視覺**：使用冷靜、專業的霧面藍綠色／湖水青（Muted Teal，`#3B8E96`）。
   - **外框**：溫潤沉穩的駝金／芥末土黃色（Ochre / Muted Gold，`#A18238`）。
4. **溫潤手作紙紋背景（Textured Cream/Washi Paper）**：
   - 底色非死白的螢幕純色，而是帶有細緻纖維顆粒感的米白手作紙／水彩紙質感（`#F8F6F0`），中和了醫療題材的生硬感，多了一份溫和人文氣息。

### 8.3 AI 繪圖提示詞配方 (Prompt Formula)
日後若需生成同系列圖標、宣傳插圖或介面視覺元素，請統一採用以下專屬 Prompt 關鍵字配方：
```text
minimalist medical line art icon, rounded square frame, muted teal and gold palette, textured cream paper background, clean flat iconography
```

---

## 9. Android 桌面圖示自適應安全邊距金框升級 (v0.6.5 - 2026-10-01)

### 9.1 更新背景與問題修正
* **問題**：在 Android 系統上安裝為 PWA 時，系統套用自適應裁切遮罩（Adaptive Icon），導致外圍立體金框被硬生生切除。
* **工程實現**：
  1. 生成專屬 `assets/icons/icon-maskable-512.png`，底色延伸溫潤紙紋，金框與針筒圖騰縮放至中央 72% 安全區（Safe Zone）。
  2. `manifest.json` 與 `manifest.webmanifest` 分離 `purpose: "any"` 與 `purpose: "maskable"`。
  3. `sw.js` 升級版本至 `antibiotics-dose-v0.6.5` 並將新圖示納入快取。
* **成果**：在 Android 各式手機桌面（三星 One UI 圓角方塊、Pixel 圓形等），金框 100% 完整保留，與「門診速查」並列時呈現完全一致的高質感雙生立體金框！

---

## 10. Zefotam 劑量設定更新 (v0.6.6 - 2026-11-15)

### 10.1 更新背景與臨床依據
* **藥品品項**：`Zefotam`（`Cefoperazone/Sulbactam`，代碼 `ZEFI01`，中國化學）。
* **規格校準**：單瓶規格更新為 `1000mg/1000mg/Vial`（每瓶含 Cefoperazone 1000mg + Sulbactam 1000mg = 2g/vial）。
* **劑量統一化**：依臨床指引與使用者指示，因本品主要經由膽汁代謝排泄（約 75%），**不論任何腎功能分級（常規/輕度 >50、中度 10–50、重度/透析/洗腎 <10），劑量皆不需調降，皆為 4g (2 vial) Q12H**。
* **安全性與完整性**：
  1. `index.html` 與 `抗生素劑量調整.html` 同步精準更新，雙主檔 SHA256 驗證 100% 吻合。
  2. 資料庫檔案 `antibiotics_database.csv` 與 `抗生素處方劑量總表.csv` 同步更新第 31 列紀錄。
  3. Service Worker 快取版號升級至 `antibiotics-dose-v0.6.6`，確保終端離線快取立即自動刷新。
  4. 其餘 30+ 種抗生素劑量、搜尋索引、A–Z 下拉快選邏輯 100% 零變動。

---

## 11. Vanlyo、Teicod、Cravit 劑量顯示文字調整 (v0.6.10 - 2026-12-08)

### 11.1 更新內容
* **Vanlyo（Vancomycin 500mg / IV）**：
  - `eGFR 10–50`：刪除「(隨 HD 後打)」，改為 `1g QD–Q3D`。
  - `eGFR < 10`：刪除「或QN、HS」，改為 `500mg Q2–3D (HD：透析後給藥)`。
* **Teicod（Teicoplanin 200mg / IV）**：
  - `eGFR < 10`：刪除「或QN、HS」，改為 `5 mg/kg Q2D (HD：透析後給藥)`。
* **Cravit（Levofloxacin 500mg/750mg / IV/PO）**：
  - `eGFR < 10`：刪除「或QN、HS」，改為 `500mg Q2D (HD：透析後給藥)`。
* **安全性與完整性**：
  1. `index.html` 與 `抗生素劑量調整.html` 同步更新，雙主檔 SHA256 驗證 100% 吻合。
  2. `antibiotics_database.csv` 與 `抗生素處方劑量總表.csv` 同步更新對應品項。
  3. Service Worker 快取版號升級至 `antibiotics-dose-v0.6.10`。
  4. 其餘抗生素劑量數據、搜尋及快選功能 100% 零變動。

---

## 12. Zavicefta 與 Vanlyo / Teicod / Cravit eGFR < 10 換行排版修正 (v0.6.11 - 2026-12-08)

### 12.1 更新內容
* **Zavicefta（Ceftazidime/Avibactam 2g/0.5g / IV）**：
  - `eGFR < 10`：刪除「或QN、HS」，維持三行置中排版，第三行為 `(HD：透析後給藥)`。
* **Vanlyo、Teicod、Cravit**：
  - `eGFR < 10`：將 `(HD：透析後給藥)` 移至第二行換行置中顯示，與整體介面視覺一致。
* **安全性與完整性**：
  1. `index.html` 與 `抗生素劑量調整.html` 同步更新，雙主檔 SHA256 驗證 100% 吻合。
  2. `antibiotics_database.csv` 與 `抗生素處方劑量總表.csv` 同步更新。
  3. Service Worker 快取版號升級至 `antibiotics-dose-v0.6.11`。
  4. 其餘抗生素劑量數據、搜尋及快選功能 100% 零變動。

---

## 13. Teicod 體重劑量計算機功能上線 (v0.6.12 - 2026-12-08)

### 13.1 功能摘要
* **顯示時機與位置**：僅於選取 **Teicod（Teicoplanin 200mg）** 時，在單藥精選卡片「📌 臨床備註」下方自動顯示「🧮 Teicod 體重劑量計算機」；切換其他藥物或關閉卡片時自動隱藏。
* **即時體重換算（200mg / vial）**：
  - 支援手動輸入病人體重（kg，含手機數字鍵盤 `inputmode="decimal"`）及常用體重快選鈕（`50` / `60` / `70` / `80 kg`）。
  - 即時列出 Loading Dose（`10 mg/kg Q12H × 3 doses`）、eGFR > 30 維持（`5 mg/kg QD`）、eGFR < 30 / HD 維持（`5 mg/kg Q2D`）之精準劑量 **mg** 與換算 **vial 數**。
* **響應式設計**：桌機三欄並排、手機直式（≤ 768px）自動切換為左右對齊精簡條列式卡片。
* **完整性驗證**：`index.html` 與 `抗生素劑量調整.html` 雙主檔 SHA256 完全一致，`sw.js` 跳版至 `antibiotics-dose-v0.6.12`，其餘藥物資料與搜尋快選功能 100% 零變動。

---

## 14. Teicod 體重劑量計算機對齊上方 4 欄完整 eGFR 分級 (v0.6.13 - 2026-12-08)

### 14.1 更新內容
* **4 欄完整對齊**：將計算機結果區塊調整為與上方藥物劑量表 1:1 對應之 4 欄完整分級（`Stat / Loading Dose`、`eGFR > 50`、`eGFR 10–50`、`eGFR < 10`）。
* **分級與頻次細節**：
  - `Stat / Loading Dose`：`10 mg/kg Q12H × 3 doses`
  - `eGFR > 50 mL/min/1.73m2 (常規/輕度)`：`QD`
  - `eGFR 10–50 mL/min/1.73m2 (中度減量)`：`QD (>30)` 與 `Q2D (<30)` 上下換行呈現
  - `eGFR < 10 mL/min/1.73m2 (重度/HD/PD)`：`Q2D` 與 `(HD：透析後給藥)` 上下換行呈現
* **安全性與完整性**：`index.html` 與 `抗生素劑量調整.html` 雙主檔 SHA256 完全一致，`sw.js` 跳版至 `antibiotics-dose-v0.6.13`，其餘藥物資料與搜尋快選功能 100% 零變動。

---

## 15. 全 `mg/kg` 藥物計算機擴充、計算機置頂及 `eGFR < 10` 文字統整 (v0.6.14 - 2026-12-09)

### 15.1 更新內容
* **區塊順序調整**：將「🧮 體重劑量計算機」移至 `4 格劑量表` 下方、`📌 臨床備註` 上方（其餘非 `mg/kg` 藥物自動隱藏計算機，視覺順序維持原樣）。
* **全 `mg/kg` 藥物計算機支援（共 6 項）**：
  - 新增支援 **Teicod**（200mg/vial）、**Cubicin**（500mg/vial）、**Amikacin**（250mg/vial）、**Gentamycin**（80mg/2ml）、**Vaway/Vfend (Voriconazole IV)**（200mg/vial）、**Zovirax (Acyclovir IV)**（250mg/vial），皆以 4 欄完整 eGFR 架構即時計算 `mg` 與 `vial`/`mL`。
* **`eGFR < 10` 顯示文字優化**：
  - **Cubicin、Amikacin、Gentamycin**：刪除「或QN、HS」，保留換行置中 `(HD：透析後給藥)`。
  - **SABS、Tolizole**：移除 `(HD：透析後給藥或QN、HS)`，僅保留 `500mg Q12H` 與 `250mg TID 或 500mg BID`。
  - **Anbicyn**：刪除 `(<10 或 HD)`，僅保留 `0.6g Q12H`。
* **完整性驗證**：`index.html` 與 `抗生素劑量調整.html` 雙主檔 SHA256 完全一致，CSV 資料庫同步更新，`sw.js` 跳版至 `antibiotics-dose-v0.6.14`。

---

## 16. Anbicyn `eGFR 10–50` 顯示文字精簡 (v0.6.15 - 2026-12-09)

### 16.1 更新內容
* **Anbicyn（Amoxicillin/Clavulanate 600mg, IV）**：`eGFR 10–50` 欄位刪除 `(10–50)`，僅保留 **`1.2g Q12H`**。
* **安全性與完整性**：`index.html` 與 `抗生素劑量調整.html` 雙主檔 SHA256 完全一致，CSV 資料庫同步更新，`sw.js` 跳版至 `antibiotics-dose-v0.6.15`。

---

## 17. 新增 Ciflogen 與 Burotam 2gm/2gm/Vial 品項 (v0.6.17 - 2026-12-15)

### 17.1 更新內容
* **Ciflogen（Ciprofloxacin IV, `2mg/ml 200ml/Btl (400mg)`, 瑞士藥廠）**：
  - 設為主要 `active` 品項，原 `Cinolone`、`Seforce`、`Ciproxin` 轉為 `inactive`（仍可透過搜尋找到）。
* **Burotam（Cefoperazone/Sulbactam IV, `2gm/2gm/Vial`, 永信藥品）**：
  - 新增獨立品項與原本 `Zefotam 1000mg/1000mg/Vial` 並存；每瓶總劑量 4g，各腎功能分級（Stat / `>50` / `10–50` / `<10`）皆為 **`4g (1 vial) Q12H`**。
* **安全性與完整性**：`index.html` 與 `抗生素劑量調整.html` 雙主檔 SHA256 完全一致，CSV 資料庫同步更新，`sw.js` 跳版至 `antibiotics-dose-v0.6.17`。







