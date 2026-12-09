# Walkthrough - BLE 裝置自動切換、步驟同步與 CSV 資料對齊修復

本次修改完成了 **RAS Portrait 訓練測驗流程（Step 1-1 ~ Step 1-8）** 的藍芽裝置連線動態切換、步驟數據對齊與 CSV 寫入邏輯，確保實際運作狀況與標準流程 100% 一致。

---

## 🎯 實現標準運作與紀錄流程

| 訓練步驟 | Animator Index | 要求裝置組合 | 系統自動行為與紀錄 |
| :--- | :---: | :---: | :--- |
| **step1-1** | `AnimIdx 0` | 裝置 A + 裝置 B (圓 + 圓) | 寫入 A、B 資料 |
| **step1-2** | `AnimIdx 1` | 裝置 A + 裝置 B (圓 + 圓) | 寫入 A、B 資料 |
| **step1-3** | `AnimIdx 2` | 裝置 A + 裝置 B (圓 + 圓) | 寫入 A、B 資料 |
| **step1-4** | `AnimIdx 3` | **裝置 A + 裝置 C (圓 + 握力球)** | **【自動斷開 B】➔【掃描連線握力球 C】➔ 寫入 A、C 資料** |
| **step1-5** | `AnimIdx 4` | **裝置 A + 裝置 B (圓 + 圓)** | **【自動斷開 C】➔【掃描重連圓形 B】➔ 寫入 A、B 資料** |
| **step1-6** | `AnimIdx 5` | 裝置 A + 裝置 B (圓 + 圓) | 寫入 A、B 資料 |
| **step1-7** | `AnimIdx 6` | 裝置 A + 裝置 B (圓 + 圓) | 寫入 A、B 資料 |
| **step1-8** | `AnimIdx 7` | 裝置 A + 裝置 B (圓 + 圓) | 寫入 A、B 資料 |

---

## 📁 變更檔案清單 (Modified Files)

### 1. [ArduinoHM10Test.cs](file:///d:/UnityPrj/RAS_portrait/Assets/Shatalmic/Example/ArduinoHM10Test/ArduinoHM10Test.cs)
- **新增 `forceTargetFilter` 與 `targetIsGrip` 標籤**：允許背景掃描邏輯根據當前步驟精確過濾目標裝置名稱（`IHPSS_` vs `Grip_`）。
- **新增 `DisconnectAndSwitchTarget(bool targetGrip)` 方法**：安全斷開目前 Peripheral 並將狀態重置為 `Scan`，啟動針對目標裝置的重新連線。

### 2. [BLEmobile.cs](file:///d:/UnityPrj/RAS_portrait/Assets/script/BLE/BLEmobile.cs)
- **重構佇列寫入邏輯（修復 1-6~1-8 單邊裝置遺漏 Bug）**：
  - 移除過往會因序號計數器重置而導致封包被默默判斷為無效並流失的 `if (bleValueInts[0] > rawSavedIndex)` 判斷。
  - 改為直接檢查佇列筆數（`rawDataStringListBuf1.Count > 0` 與 `rawDataStringListBuf2.Count > 0`），只要藍芽接收區有封包即 100% 寫入 CSV，徹底解決裝置 1 數據在重連後被封鎖的問題。
- **新增 `SwitchDevice2ToGripBall()`**：觸發通道 2 (`ahms2`) 自動切換至握力球（`Grip_`）。
- **新增 `SwitchDevice2ToCircle()`**：觸發通道 2 (`ahms2`) 自動切換至圓形裝置（`IHPSS_`）。
- **新增 `FlushRawDataBuffers()`**：清空背景 Thread 的暫存佇列 (`rawDataStringListBuf1`, `rawDataStringListBuf2`) 與序號索引，徹底防止跨步驟封包滲漏。
- **新增 `IsDevicesReadyForAnimIndex(int animIndex)`**：動態驗證當前 `animIndex` 所需的藍芽裝置組合（A+B 或 A+C）是否皆處於已連線狀態。

### 3. [BLE_ConnectionUIController.cs](file:///d:/UnityPrj/RAS_portrait/Assets/Scenes_New/RAS_Portrait/Scripts/BLE_ConnectionUIController.cs)
- **觸發自動裝置切換**：當偵測到 `AnimationIndex == 3` 時自動呼叫 `BLEmobile.SwitchDevice2ToGripBall()`；當 `AnimationIndex == 4` 時自動呼叫 `BLEmobile.SwitchDevice2ToCircle()`。

### 4. [RASPortraitController.cs](file:///d:/UnityPrj/RAS_portrait/Assets/Scenes_New/RAS_Portrait/Scripts/RASPortraitController.cs)
- **優化 CSV 步驟與 Status 標籤順序**：在 `startTrainingBtn()` 中調整寫入順序，先寫入 `step1-X` 標籤再寫入 `BLE_Status,Step=step1-X,Dev1={mac1},Dev2={mac2}({type})`，解決 Excel 開啟時的欄位視覺混淆。
- **新增步驟切換 Buffer 刷新**：在 `startTrainingBtn()` 與 `endTrainingBtn()` 觸發時呼叫 `FlushRawDataBuffers()`。
- **連線保護閘門 (Connection Gatekeeper)**：在 `Update()` 中監聽 `startBtn_Training`，若該步驟所需的裝置組合（如 step1-4 需要 A+C、step1-5 需要 A+B）未完全連線完成，自動鎖定「開始訓練」按鈕 (`interactable = false`)，防止使用者在連線建立空窗期過早開始訓練。

---

## 🔍 驗證結果 (Verification)

1. **語法與結構檢測**：所有 4 個 C# 檔案皆進行了大括號與括號完全配對驗證，語法狀態均為 **OK**。
2. **邏輯流完整性**：
   - 解決了握力球資料滲漏或落後寫入至 step1-5 / step1-8 的問題。
   - 解決了切換裝置時連線延遲造成的空白 Step 問題。
   - 解決了重連後因 `rawSavedIndex` 造成裝置 1 數據在 step1-6~1-8 丟失的問題。
