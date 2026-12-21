# RAS 專案 API 架構與跨平台（Windows / VR）整合總結

## 1. 目前專案的 API 現況

### (1) 後端網路 API（Web API）
- **`SlowJogging.cs` 本身沒有直接呼叫 API**，僅負責超慢跑計時、節拍器播放、分段流程（1 / 6 / 6 分鐘與休息）及 UI 切換。
- **間接串接流程**：
  - 每段結束時，`SlowJogging.OnJogSegmentFinished()` 呼叫 `BPMPanel.stopTrainingBtn()`，將步數、BPM、`walkTime` 等寫入 `apiPreUploadData`。
  - 最後一段結束時，呼叫 `BPMPanel.endTrainingBtn()` → 透過 `Gamemanager` 取得 `apiConnect` 並執行 `StartCoroutine(apiConn.saveRasData())`。
- **後端實作位置**：`Assets/Scripts/API/apiConnect.cs`
  - 伺服器根路徑：`https://aifreecare.tw/aifreetech-web/php/gameapi/test/`
  - RAS 訓練資料上傳 Endpoint：`lv_data_addj_RAS.php`（HTTP POST、JSON 格式、Bearer Token 驗證，內含帳號資訊、訓練統計與 Base64 編碼的原始 CSV 紀錄）。
  - 同檔案亦包含登入、註冊、歷史紀錄查詢、醫師查詢個案與版本檢查等 API。

### (2) 軟硬體整合底層 API（BLE 藍牙套件）
- 專案引入第三方套件 **Shatalmic Bluetooth LE**，各平台底層實作位於 `Assets/Plugins/`：
  - **Android**：`Assets/Plugins/Android/unityandroidbluetoothlelib.jar`（Java 原生 `.jar` 函式庫）
  - **iOS**：`Assets/Plugins/iOS/UnityBluetoothLE.mm`（Objective-C++）
  - **macOS**：`Assets/Plugins/BluetoothLEOSX.bundle`
- **注意**：
  - `unityandroidbluetoothlelib.jar` 是**第三方現成套件**，專案中沒有自行開發的 `.java` 底層原始碼；自行開發的部分為上層 Unity C# 串接邏輯、步數演算法與訓練流程。
  - 專案目前**沒有 Windows 專用的 BLE 底層套件**，`.jar` 無法在 Windows 上執行。

---

## 2. 未來擴充至 Windows 電腦 / VR 頭戴裝置（整合 sEMG 感測器）

| 目標平台 | 底層作業系統 | sEMG 感測器建議通訊方式 |
| :--- | :--- | :--- |
| **一體機 VR**（Meta Quest / PICO / VIVE Focus） | Android | 可沿用現有 Android BLE `.jar`（補齊新版 Android 藍牙權限 `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT`）。 |
| **Windows 電腦 / PCVR** | Windows | 1. **WinRT BLE API**（透過第三方 Windows BLE `.dll` 插件或廠商 Windows SDK）<br>2. **USB Dongle / 序列埠**（C# `SerialPort` / COM Port，低延遲且穩定）<br>3. **Wi-Fi / Socket 橋接**（UDP / TCP / OSC / LSL 跨程序轉傳） |

---

## 3. 建議架構：硬體抽象層介面（`ISensorReceiver`）

### 功能說明：硬體抽象層介面解耦底層通訊在做什麼？
硬體抽象層（Hardware Abstraction Layer, HAL）的核心概念是**建立一個「統一的軟體插座（標準介面）」**（例如 `ISensorReceiver`），將「底層硬體怎麼連線、怎麼收封包」與「上層應用程式怎麼用這些資料」完全切開：

1. **統一定義資料與操作規格**：介面只規定上層需要的標準能力，例如「開始連線（`Connect`）」、「斷開連線（`Disconnect`）」、「觸發校正（`Calibrate`）」以及「拋出即時感測數據事件（`OnSensorDataReceived`）」。
2. **各平台／各硬體獨立實作底層細節**：
   - **Android／一體機 VR**：實作 Android 轉接器，負責呼叫 BLE `.jar`、處理 Android 藍牙權限與 GATT 訂閱。
   - **Windows／PCVR**：實作 Windows 轉接器，負責呼叫 WinRT BLE `.dll`、USB Serial（COM Port）或 UDP／LSL 橋接。
   - **測試環境（Mock）**：實作模擬器轉接器，直接產生模擬的步態或 sEMG 波形。
3. **上層業務邏輯完全「只認介面、不認硬體」**：Unity 上層模組（`SlowJogging`、`StepCounter`、sEMG 演算法、`apiConnect`）只訂閱 `ISensorReceiver` 傳來的標準數據，完全不需要知道資料是從 Android 藍牙、Windows USB 還是模擬器來的。

### 為何這麼做？（解決的核心痛點與策略價值）
1. **解決「改硬體或換平台就要重寫整套系統」的痛點**：
   - 若沒有解耦，上層計步、節拍回饋與 UI 腳本會直接綁死 Android BLE `.jar`；未來要移植到 Windows PCVR 或更換不同廠牌的 sEMG 感測器時，所有上層腳本都必須大改，極易改壞既有功能。
   - 解耦後，換平台或換感測器只需新增／替換對應的底層轉接器，上層核心演算法與後端 API 上傳邏輯一行都不用改。
2. **一套程式碼同時支援多終端場域，大幅降低維護成本**：
   - 居家復健（Android 手機／平板）、沉浸式訓練（一體機 VR）與醫院臨床（Windows PCVR + 高取樣率 sEMG）可共用同一套 Unity 核心專案，避免拆成多套專案造成版本分裂與重複除錯。
3. **加速開發與驗證效率**：
   - 開發人員在沒有實體感測器或僅使用 Windows 電腦時，可透過 Mock 實作直接進行完整流程測試與演算法調校，不再被實體硬體或特定作業系統卡住開發進度。
4. **保留未來擴充彈性**：
   - 未來若需導入新型態生理感測器（如 IMU、心率帶、多通道高頻 sEMG），只需實作同一介面即可無縫接入現有系統。

### 優缺點評估
- **優點**：
  1. **跨平台省工**：Android、一體機 VR、Windows PCVR 共用同一套上層邏輯與後端 API。
  2. **換硬體不痛**：更換 sEMG 廠商或傳輸介面（BLE / USB / Wi-Fi）時，只需新增底層實作。
  3. **方便開發測試**：可建立假資料模擬器（Mock），不接實體感測器即可在 Unity Editor 測試流程。
- **缺點與解決方案**：
  1. **初期開發與舊程式重構**：需要花時間整理既有的 `StepCounter` / `BPMPanel` 綁定。
  2. **平台特有功能差異**（Android 權限彈窗、Windows COM Port 選擇、各廠商校正指令）：
     - **解法 1**：透過編譯條件（`#if UNITY_ANDROID` / `#if UNITY_STANDALONE_WIN`）與工廠模式自動切換底層實作。
     - **解法 2**：將權限與裝置選擇獨立於「連線設定 UI」，連線後進入訓練場景即完全一致。
     - **解法 3**：以統一方法（如 `Calibrate()`）或選配介面（如 `ICalibratable`）隔離各廠商特有指令。

---

## 4. 計畫書可直接套用的精簡句

- **完整跨平台一句話（含 Android + Windows/PCVR + 後端 API）**：
  > 結合 Android Java 底層 BLE 套件與 Windows 原生通訊 API（WinRT BLE `.dll`／USB SDK），將 sEMG 生理感測器整合至 Unity（支援行動裝置、一體機 VR 與 Windows PCVR）進行即時互動，並透過 HTTPS RESTful Web API（JSON）上傳訓練與生理數據至後端資料庫。

- **強調硬體抽象層架構一句話**：
  > 透過硬體抽象層介面（`ISensorReceiver`）解耦底層通訊，使 Android／一體機 VR（BLE `.jar`）與 Windows／PCVR（WinRT BLE `.dll` 或 USB／UDP 橋接）能共用同一套 Unity 上層步態／sEMG 演算法與後端 API 上傳邏輯。

