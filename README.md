# AirAware｜空氣品質行動助手

115 學年度應用軟體實習 — 第 12 組 Android Java 期末專題。

AirAware 整合 Open-Meteo 空氣品質資料、逐時預報、城市收藏、SQLite 歷史紀錄及文字轉語音功能。完整原始碼位於 [MyApplication](./MyApplication)，詳細架構與操作方式請見 [開發說明](./MyApplication/README.md)。

## 取得與執行專案

1. 在 Android Studio 選擇 **Get from VCS**，使用原始專案網址：`https://github.com/allen931120/AirAware.git`。
2. Clone 後，開啟儲存庫內的 `MyApplication` 資料夾，而非外層儲存庫。
3. 安裝 Android SDK Platform 35，使用相容的 JDK 17、AGP 8.9.2 與 Gradle 8.11.1。
4. **目前儲存庫缺少 Gradle Wrapper JAR 及 gradlew / gradlew.bat。** 如無法直接 Sync，依 [開發說明](./MyApplication/README.md) 先建立 Java Empty Views Activity 基礎專案並保留 Android Studio 生成的 Wrapper，再匯入原始碼及相容設定。
5. Gradle Sync 後執行 Build，選擇可連網的 Android 模擬器（API 34 或 35）或裝置，按 Run。

> 本專案使用 Open-Meteo Air Quality API，無需 Google Maps API 金鑰。空品資料是模型估算，並非官方測站即時實測。AQI 使用美國 AQI 分級。

## 主要功能及人工驗收清單

下表是交接用測試步驟，不代表所有項目已通過。實際執行時應記錄裝置、日期、結果及截圖。

| 項目 | 操作 | 預期結果 |
| --- | --- | --- |
| 即時查詢 | 連網選擇城市並重新查詢 | 顯示城市 AQI、懸浮微粒及模型時間；失敗顯示錯誤 |
| 逐時預報 | 開啟 12 小時預報 | 顯示最多 12 筆資料 |
| 收藏 | 收藏城市、開啟收藏清單、長按移除 | 清單新增、確認後移除 |
| 歷史資料 | 查詢後開啟歷史紀錄，再重新啟動 APP | 顯示已儲存紀錄且不重複 |
| 離線快取 | 成功查詢後關閉網路，再查詢同一城市 | 使用舊資料及離線提示 |
| 朗讀 | 點選語音朗讀 | 中文 TTS 播放；若無語音引擎則提示 |
| 動畫 | 重新查詢並觀察等待畫面 | 載入期間顯示 Lottie 動畫，結束後停止 |

若查詢失敗先檢查網路、Logcat 與系統時間；若無法朗讀，檢查 Android 的文字轉語音設定。不要將模擬或缺失的資料標為成功測試。

## 展示與協作

- [第 12 組操作展示影片](https://youtube.com/shorts/mqMdCRKQKIE)
- [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
- [專案原始儲存庫](https://github.com/allen931120/AirAware)

文件交接採獨立分支及 Pull Request，原有 Android 程式碼保持不變。此 README 由組長授權以 AI 輔助整理，供組員查核與實際測試。
