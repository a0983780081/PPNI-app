# Pomni 互動式螢幕保護程式 App (iOS 原生 SwiftUI 專案)

專為 iPhone 16 Pro Max 設計，支援通過 **GitHub Actions 雲端免費編譯 `.ipa`** 並使用 **SideStore** 直接在手機自動續簽安裝。

## 特色功能
- **6 種互動表情與狀態機**：星空仰望待機、Chill Chuckle 淡定偷笑、星星眼驚喜、害羞開心大笑、呆萌焦慮波浪嘴、發現被困住敲螢幕驚慌。
- **雙數值情感系統**：摸頭會提升「親密度」並冒愛心；連續戳螢幕或拍打玻璃會提升「數位焦慮值」，超過 65% 會觸發 **數位馬戲團 RGB 故障閃爍 + 三連敲螢幕震動回饋**。
- **原生硬體整合**：
  - `CoreMotion` 三軸陀螺儀視差（傾斜手機時星空、螢火蟲與 Pomni 會產生立體位移）。
  - `UIImpactFeedbackGenerator` 細膩震動回饋。
  - 底部專屬 **EXIT 傳送門滑動解鎖條**。
- **內建相簿圖庫綁定**：開啟 App 後點右上角圖示，可直接將你儲存的 5 張 3D Pomni 表情圖綁定到對應狀態（離線永久保存）。

## Windows 免 Mac 編譯 `.ipa` 步驟
1. 在 GitHub 建立一個新的 Repository（公開或私人皆可）。
2. 將本資料夾內的所有檔案（包含隱藏的 `.github` 資料夾）上傳到該 Repository。
3. 點擊 GitHub 頁面上方的 **Actions** 分頁 → 選擇 **Build Pomni iOS IPA** → 點 **Run workflow**（或推送後自動觸發）。
4. 等待約 2 分鐘編譯完成，在下方 **Artifacts** 下載 `PomniInteractive-IPA.zip`，解壓縮取得 `PomniInteractive.ipa`。
5. 傳到 iPhone 後用 **SideStore** 開啟安裝即可！
