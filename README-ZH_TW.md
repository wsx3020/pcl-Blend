[简体中文](README.md) | [English](README-EN.md) | **繁體中文**

<div align="center">

<img src="Plain Craft Launcher 2/Images/icon.png" alt="Logo" width="96" height="96">

# pcl-Blend

基於 PCL 與 PCL CE 二次開發的 Minecraft 啟動器

[![Release](https://img.shields.io/github/v/release/wsx3020/pcl-Blend?style=flat-square&label=release)](https://github.com/wsx3020/pcl-Blend/releases)
[![Issues](https://img.shields.io/github/issues/wsx3020/pcl-Blend?style=flat-square)](https://github.com/wsx3020/pcl-Blend/issues)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square)](https://get.dot.net/10)

[下載最新版本](https://github.com/wsx3020/pcl-Blend/releases/latest) ·
[回報問題](https://github.com/wsx3020/pcl-Blend/issues/new/choose) ·
[更新日誌](https://github.com/wsx3020/pcl-Blend/releases)

</div>

## 簡介

**pcl-Blend** 是基於 [PCL](https://github.com/Meloong-Git/PCL)（原作者 龍騰貓躍）與 [PCL CE](https://github.com/PCL-Community/PCL-CE)（PCL 社群版）二次開發的 Minecraft 啟動器，在社群版的基礎上繼續做介面整理、可用性修補與細節打磨。

- 目前版本：**1.0.0**（上游基線 PCL CE 2.12.1）
- 執行平台：Windows 10 1809 (17763) 以上，需要 [.NET 10 Desktop Runtime](https://get.dot.net/10)
- 單檔案發佈，下載後雙擊即可執行，無需安裝

> 本專案為個人維護的非官方分支，與 PCL 官方、PCL CE 團隊沒有隸屬關係。遇到問題請回報到[本儲存庫](https://github.com/wsx3020/pcl-Blend/issues)，**請不要向上游儲存庫回報**。

## 相對上游的主要改動

### 介面與主題

- **統一主題色**：設定頁原有的淺色/深色兩套「配色」下拉框合併為 11 檔主題色卡（天空藍 / 龍貓藍 / 死機藍 / 青色 / 薄荷 / 綠色 / 檸檬 / 橙色 / 紅色 / 玫紅 / 紫色），由 LCH 色彩空間統一產生全部色板資源，XAML 全部走 `DynamicResource`
- **依桌布自動取色**：可從自訂背景圖擷取主色相作為強調色（可在設定中開關）
- **移除「側欄位置 / 側欄功能」設定**：側欄固定為左側窄欄，移除原版/增強兩套側欄與摺疊按鈕的無用程式碼
- **恢復「軟體資訊」頁**：補回左欄入口與路由，並在「關於」卡片補齊致謝名單與 MC 百科連結
- **通知圖示修正**：修正通知氣泡中圖示不顯示（描邊寬度被誤設為 0）與 4 個圖示資源缺失
- **全螢幕留白修正**：全螢幕時不再於左下角露出桌面桌布
- **資源詳情頁捲軸統一**：左右兩欄皆使用細捲軸，並消除捲軸與卡片重疊

### 啟動與實例

- **檔案檢查分級**：將「實例檔案是否完整」細分為 完整 / 僅缺選用資源 / 缺必要檔案 / 實例損毀 四級，僅缺選用資源時只記日誌放行，不再一律攔下
- **取消啟動修正**：修正「按下取消但遊戲仍被啟動」的競態問題
- **啟動進度修正**：啟動階段文字改為顯示最內層子任務名稱，進度條平滑度與寬度一併調整
- **解除「必須先登入正版帳號」限制**：建立設定檔時可直接選擇 正版 / 第三方 / 離線 三種驗證方式，不再強制先綁定微軟帳號（單一實例上使用者自行設定的登入要求仍然保留）

### 其他

- **移除內建 AI 助理**：移除頂欄入口、右側面板、錯誤與存檔的「傳送給 AI」按鈕及 11 個相關設定
- **多人連線頁修正**：修正點擊左欄「伺服器」後被彈回連線房間的問題
- **品牌與更新來源**：整體更名為 pcl-Blend，更新檢查與回報入口指向本儲存庫

## 下載

前往 [Releases](https://github.com/wsx3020/pcl-Blend/releases/latest) 下載 `pcl-Blend-v<版本>.exe`。

- 單檔案、免安裝、雙擊即用
- 目錄內附自簽憑證 `BlendLauncher.cer` 與 `安裝證書信任.cmd`；若想消除「未知發行者」提示，可執行一次腳本把憑證安裝到「受信任的根憑證授權單位」（**僅在你信任本專案時執行**）

## 從原始碼建置

環境：Windows + [.NET 10 SDK](https://get.dot.net/10)

```powershell
git clone https://github.com/wsx3020/pcl-Blend.git
cd pcl-Blend

# 建置整個方案
dotnet build "Plain Craft Launcher 2.slnx" -c Debug -p:Platform=x64

# 發佈單檔案（Release）
dotnet publish "Plain Craft Launcher 2/Plain Craft Launcher 2.csproj" `
  -c Release -p:Platform=x64 -r win-x64 --self-contained `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -o ./publish
```

產物位於 `./publish`，主程式為 `Plain Craft Launcher 2.exe`。

> 注意：`Resources/linkd.exe`、`Native/pcl_lab_engine.dll` 等二進位檔是**建置所需的資源資產**（以 `EmbeddedResource` 內嵌），請勿刪除。

## 目錄結構

| 路徑                                  | 說明                         |
| ----------------------------------- | -------------------------- |
| `Plain Craft Launcher 2/`           | 主程式（WPF，.NET 10）           |
| `PCL.Core/`                         | 核心程式庫（設定、網路、生命週期、UI 基礎設施等） |
| `PCL.Core.SourceGenerators/`        | 設定項的來源產生器                  |
| `PCL.Core.Test/`                    | 單元測試                       |
| `docs/`                             | 開發與改造紀錄文件                  |
| `Plain Craft Launcher 2/Resources/` | 首頁 Web、實驗箱、圖示、第三方資源        |

## 授權條款

- `Plain Craft Launcher 2/` 目錄沿用上游的[《PCL 分發有限許可》](Plain%20Craft%20Launcher%202/LICENCE)
- 其餘目錄使用 [Apache License 2.0](LICENSE)
- 上游著作權歸 龍騰貓躍 / PCL 社群（PCL CE）所有；本儲存庫僅在其基礎上修改，並保留全部原始著作權聲明
- 第三方元件與素材的授權清單見程式內「設定 → 軟體資訊 → 授權條款」以及 `Plain Craft Launcher 2/metadata.json`

## 致謝

- **龍騰貓躍** —— PCL 原作者，沒有 PCL 就沒有這個專案
- **PCL CE 開發團隊（PCL-Community）** —— 社群版的維護者
- **美西螈開發團隊** —— PCL CE 分支的前維護團隊
- **Verse** —— Verse 啟動器專案
- **[MC 百科](https://www.mcmod.cn/)** —— 提供模組名稱的中文翻譯與相關資料
- **DeepSeek** —— 提供 AI 編碼支援
- 以及 PCL / PCL CE 的所有貢獻者與回報者

## 回報

- Bug / 功能建議：[Issues](https://github.com/wsx3020/pcl-Blend/issues/new/choose)
- 回報問題時請附上 `PCL/Log/` 下對應的日誌檔，可大幅提升定位速度
