> 🌐 **語言 / Language**: [English](Home) · **繁體中文**

# RollTag：為海量照片與影片打造的本機片庫

RollTag 是一套針對 Mac 本機或外接硬碟設計的**本機素材檢視器與標籤庫**。檔案永遠留在原位，不上傳雲端、不自動搬移到新的「資料庫」資料夾。

介面跟著 macOS 系統語言：繁體中文 Mac 顯示繁體中文，英文 Mac 顯示英文。您**不需要**申請或輸入任何 API Key，即可暢快瀏覽、播放原檔、手動打標、搜尋或清理重複檔案。

本 Wiki 是為那些**手邊有多年相機記憶卡備份、手機備份、旅遊硬碟，以及照片短片混雜資料夾**的使用者而寫——為了解決 Finder 開啟緩慢、系統預覽（Preview）一次只能開一張的痛點。

---

## 第一天即可上手的功能

1. [安裝](Getting-Started-zh-Hant)並將外接硬碟或資料夾拖入視窗。
2. 等待背景建立資料庫與索引（大型硬碟或海量檔案需要一些時間）。格線縮圖會即時逐一呈現，您可以立即開始點選瀏覽，不必等待全部掃描完畢。
3. 以原始畫質[檢視照片與播放影片](Viewing-Photos-and-Videos-zh-Hant)：支援原生全螢幕、觸控板雙指捏合放大、流暢播放短片，並能以快速鍵快速翻看上一張／下一張。
4. 隨後可針對真正在乎的旅行或特定人物進行[標籤與搜尋](Tags-and-Search-zh-Hant)。您不需要一次標註所有檔案，只標重點即可。
5. 匯入 [GPX 航跡](GPX-Tracks-and-Geotagging-zh-Hant)，非破壞性地為微單相機照片自動補上經緯度地名。
6. 當同一張照片或短片有兩三份複本時，使用[重複檔案比對](Duplicates-and-Disks-zh-Hant)輕鬆清理空間。

---

## 誰適合使用 RollTag？

- **硬碟裡放滿手機與相機備份的人**：JPEG、HEIF、相機 RAW 與短片全混在同一資料夾，想要快速翻找與檢視原檔。
- **旅遊與生活活動記錄者**：想把它當成流暢看圖看片軟體，日後又能透過「海邊」、「城市」或「人名」秒速找出片段。
- **影片創作者與剪輯師（B-roll 素材倉庫）**：活動紀錄、空鏡素材必須留在專用外接硬碟上，以便在下個剪輯專案快速搜尋調用。

照片與短片可共存於同一個倉庫中。拔除外接硬碟時標籤仍留在該硬碟；下次插回，立即就能再次搜尋與播放。

---

## 誰不適合使用？

- RollTag **不是剪輯軟體**（沒有多軌時間軸、調色或複雜轉場）。剪輯成片請回到您慣用的剪輯工具（如 FCP、DaVinci Resolve、Premiere）。
- 它不是 Apple Photos / iCloud 相簿，不提供雲端相簿同步或線上社群分享。
- 本軟體支援 **macOS 14+**，為單機獨立運作工具。

---

## 目錄指引

- [[快速開始|Getting-Started-zh-Hant]] — 安裝說明、加入硬碟、掃描機制
- [[瀏覽照片與影片|Viewing-Photos-and-Videos-zh-Hant]] — 瀏覽、原檔播放、全螢幕、雙指放大
- [[標籤與搜尋|Tags-and-Search-zh-Hant]] — 目錄過濾、關鍵字、手動標籤、內建使用說明
- [[GPX 軌跡與地名|GPX-Tracks-and-Geotagging-zh-Hant]] — 匯入軌跡、相機時鐘校正、非破壞性地標標註
- [[重複檔案與硬碟|Duplicates-and-Disks-zh-Hant]] — 複本清理、遺失檔案處理、硬碟插拔管理
- [[AI 智慧打標|Optional-AI-Tagging-zh-Hant]] — 三大本機模型（Apple Vision、Florence-2、RAM++）與雲端 LLM 深度分析評測

詳細產品規格請參閱倉庫內的 [SPEC.md](https://github.com/ticktock35/RollTag/blob/main/SPEC.md)。下載最新版本請前往 [Releases](https://github.com/ticktock35/RollTag/releases)。
