<p align="center"><img src="assets/icon.png" width="128" alt="Glass Island" /></p>
<h1 align="center">Glass Island</h1>
<p align="center">Windows 11 浮動媒體控制膠囊 · Portable 免安裝</p>
<p align="center"><a href="https://github.com/kkbox2a/GlassIsland/releases/latest">最新版本與下載</a></p>

## 功能

- 顯示 Windows 系統媒體來源的封面、歌名及進度，依來源能力提供播放／暫停、上一首、下一首及進度控制。
- 平滑展開／收合，支援螢幕選擇、位置、尺寸與透明度調整。
- 精簡播放按鈕附近不觸發展開；其他區域預設停留250ms展開，播放按鈕保持原位。
- 展開介面直接提供齒輪設定、固定／解除及退出；系統匣可操作隱藏的膠囊。
- 設定頂部顯示目前版本、Release notes及檢查更新。

## 下載與使用

1. 從[最新版 Release](https://github.com/kkbox2a/GlassIsland/releases/latest)下載 `GlassIsland-win-x64.zip`，可使用同頁的 `SHA256SUMS.txt` 核對完整性。
2. 解壓整個資料夾並執行 `GlassIsland.exe`，請保留所有DLL與資源。
3. 開啟支援Windows系統媒體資訊的播放程式；沒有來源時膠囊預設隱藏，可由系統匣或再次執行EXE開啟設定。
4. 從v0.1.9起，發現新版可直接按「下載並更新」，程式會核對SHA256、解壓、替換並重新啟動；啟動失敗會嘗試回復原版。設定在 `%LOCALAPPDATA%\GlassIsland`。

需要Windows 11 x64，不需另裝.NET或Windows App SDK，不要求管理員權限。目前未簽章，可能顯示SmartScreen提示；不要求關閉安全功能。

## 更新與隱私

每日首次啟動最多自動檢查一次，會先記錄本機日期，因此離線或失敗時，同日重開也不會自動重試。手動檢查至少間隔30秒，並遵守GitHub限流等待時間。沒有背景輪詢，也不內含GitHub token。下載與安裝只在您按「下載並更新」後執行，可在準備完成前取消。

只向本專案公開Release API查詢更新，沒有遙測、背景音訊錄製或畫面擷取。

## 開發預覽版限制

尚未完成所有實機驗收。實體混合DPI、乾淨VM、睡眠／解鎖及完整24小時壓力測試仍待完成。來源不支援的控制會停用；RDP或Windows關閉效果時Acrylic模糊可能不可用，不是Apple原生Liquid Glass。

本儲存庫只提供介紹、圖示與編譯版下載，**不公開原始碼**。
**只有最新版提供程式附件；舊Release保留版本說明供查閱，不再提供舊版程式下載。**

程式內更新需要完整、可寫入的Portable專用資料夾，遇到混入其他檔案或內容被修改會停止以保護資料。v0.1.8需先下載本版一次；從v0.1.9開始支援內建更新。

## v0.1.10
設定採霧藍、灰綠與淡紫圓角卡片分區，搭配細邊框與標題色條；提供淺色、深色及系統高對比配色。

## v0.1.11
新增點擊穿透的淡色橫槓隱藏模式；按住Ctrl並停留0.5秒、單擊系統匣或設定按鈕可恢復。可獨立調整橫槓透明度；選用Ctrl+Alt+H切換。

## v0.1.12
修正隱藏橫槓被一般視窗覆蓋：橫槓固定置頂，切換視窗及置頂狀態遺失時自動修復，不搶焦點。全螢幕時仍暫時消失。
