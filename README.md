# globalban-resource

GlobalBan FiveM 資源「公開發行鏡像」。

此 repo **僅**存放編譯後的資源發行檔（`server.js` / `client.js` / `fxmanifest.lua`）與簽章 `version.json`，
供中央 API 免 token 取得最新版以驅動 FiveM 資源的雙層自動更新。

> ⚠️ 後端原始碼與反規避核心邏輯**不在此** repo（位於私有 repo `Sun-Digital-Dev-LLC/Globalban-TW`）。
> 本鏡像由該 repo 的 release workflow 於每次發版時自動發佈。