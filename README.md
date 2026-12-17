# 易遊網機票爬蟲 GUI（已停止維護）

> [!WARNING]
> 本專案停止維護並封存，僅供查閱歷史版本。後續版本、問題回報與維護請前往 [samson1357924/eztravel_scraper](https://github.com/samson1357924/eztravel_scraper)。

## 轉移到新專案

請先停止舊排程並備份設定與 Excel 紀錄，再依 [GUI 遷移指南](https://github.com/samson1357924/eztravel_scraper/blob/main/MIGRATION.md) 設定新版 CLI 或自架工作台。可從 [v1.0.0 發布頁](https://github.com/samson1357924/eztravel_scraper/releases/tag/v1.0.0) 取得首版。

請勿沿用舊版瀏覽器憑證，或把 Cookie、cURL、密碼與權杖貼到第三方網站或公開討論區。若曾分享，請撤銷相關工作階段並輪換憑證。

## 📋 Changelog
### [V1.2.0] - 2026-04-07
- **Excel 整合**：新增「Excel 記錄」分頁，支援自動追蹤每日票價變動。
- **互動優化**：
    - 將「儲存設定」移動至右下角執行區域，實現全域配置同步。
    - 移除原本的分頁儲存按鈕，簡化操作流程。
- **佈局調整**：
    - 增大預設視窗尺寸至 1000x800。
    - 將爬蟲核心參數（目標價、日期、頻率）移出分頁標籤，設為始終可見的獨立區塊。
- **數據邏輯**：更新 `scraper.py` 以支援完整票價採集，確保 Excel 記錄的數據完整性。

### [V1.1.0] - 2026-04-06
- **繁體字體修正**：修正 Windows 平台上分頁標籤顯示為簡體字的問題。
- **啟動穩定性**：優化初始化順序，修復啟動時可能發生的崩潰。

### [V1.0.0] - 2026-04-06
- **GUI 正式版**：從 CLI 遷移至 CustomTkinter 圖形介面。

## ⚖️ License
本專案採用 **MIT License**。
