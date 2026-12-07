# AISimGameGenerator-NoApiCall

## 用白話設計你的經營策略遊戲

描述世界背景、資源、行動、隨機事件與勝敗條件，交由外部 GPT 產生完整遊戲規格，再上傳至本機生成器。通過驗證並核准後，就能在瀏覽器中開始遊玩。

從手搖飲店、工廠、農場，到城堡防衛與海域探險，同一套引擎依規格呈現不同玩法。每一回合由你配置資源、選擇行動，觀察決策帶來的變化。

# AI理解白話需求，無需額外呼叫LLM的tokens費用，每個月幾十美金，無限制開發

用AI寫程式，費用分兩種:
1. 依據帳戶，每個星期，有一定的用量，例如使用Codex。
2. 在程式中，呼叫AI，即API呼叫，依據tokens，每次呼叫都要付費。

我的平台，每個月只要幾十美金，就可以無限量使用。但是寫的程式有限制類型，目前實作ERP Generator、與WebSite Generator。另外，回合制經營模擬遊戲（Turn-Based Management Simulation）
## 主要功能

- **回合決策與資源管理**：支援行動成本、參數、升級、解鎖、隨機事件與勝敗判定，由本機 Python 引擎統一計算。
- **可視化遊戲介面**：依規格顯示資源卡片、目標進度、幾何場景、歷史圖表與回合結算；提供動畫回饋及可選音效。
- **自動存檔與續玩**：成功操作後自動保存至 SQLite，支援手動存檔、備份與從歷史存檔建立新場次。

本機結構與規則驗證不等於確認玩法已完整符合白話需求；仍需實際試玩與確認。

## 60 秒遊戲介紹影片

從幽靈海域的資源管理、聲納升級與探索決策，到回合結算、存檔與火星殖民防線，最後展示寶藏達標、確認撤離及勝利結算。影片為 1920 × 1080、30 FPS，包含中文旁白、繁體中文字幕與配樂。

[![觀看 60 秒遊戲介紹影片：資源管理、探索、回合結算與撤離勝利](docs/images/game-promo-60s.jpg)](https://github.com/Yi-Hu-Yueh/AISimGameGenerator-NoApiCall/raw/refs/heads/main/docs/videos/Game_Generator_Promo_60s_1080p.mp4)

[點此觀看／下載完整影片（MP4，60 秒）](https://github.com/Yi-Hu-Yueh/AISimGameGenerator-NoApiCall/raw/refs/heads/main/docs/videos/Game_Generator_Promo_60s_1080p.mp4)

## 本專案操作畫面

以下兩張均為本專案實際介面，點選圖片可放大。

<table>
  <tr>
    <th width="50%">遊戲庫：選擇不同經營世界</th>
    <th width="50%">手搖飲遊戲：場景、資源與決策</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/images/game-library.jpg"><img src="docs/images/game-library.jpg" alt="AISimGameGenerator 遊戲庫，展示手搖飲、工廠與農場遊戲入口" width="100%"></a></td>
    <td valign="top"><a href="docs/images/tea-gameplay.jpg"><img src="docs/images/tea-gameplay.jpg" alt="手搖飲遊戲實際畫面，包含街邊店鋪場景、現金與原料、行動、升級及歷史圖表" width="100%"></a></td>
  </tr>
</table>

## 遊戲下載

以下 **2 個壓縮檔皆包含遊戲執行檔（EXE）與使用說明（Word 操作手冊）**。

| 遊戲 | 下載 | 壓縮檔內容 |
| --- | --- | --- |
| 地球毀滅－火星殖民與怪物生存戰 | [下載 ZIP](https://github.com/Yi-Hu-Yueh/AISimGameGenerator-NoApiCall/raw/refs/heads/main/---%E5%9C%B0%E7%90%83%E6%AF%80%E6%BB%85%EF%BC%8D%E7%81%AB%E6%98%9F%E6%AE%96%E6%B0%91%E8%88%87%E6%80%AA%E7%89%A9%E7%94%9F%E5%AD%98%E6%88%B0.zip) | 遊戲 EXE ＋ 遊戲操作手冊 |
| 幽靈海域－八日尋寶大逃亡 | [下載 ZIP](https://github.com/Yi-Hu-Yueh/AISimGameGenerator-NoApiCall/raw/refs/heads/main/---%E5%B9%BD%E9%9D%88%E6%B5%B7%E5%9F%9F%EF%BC%8D%E5%85%AB%E6%97%A5%E5%B0%8B%E5%AF%B6%E5%A4%A7%E9%80%83%E4%BA%A1-r1.zip) | 遊戲 EXE ＋ 遊戲操作手冊 |

下載後請先完整解壓縮，閱讀壓縮檔內的操作手冊，再執行遊戲 EXE。

生成器安裝包與完整原始碼尚未提供。獨立遊戲 EXE 匯出已完成本機建置與執行測試；乾淨、未安裝 Python 的 Windows 環境驗證仍待完成。

## 授權方式

本專案採用 [TIGER Noncommercial License 1.1](LICENSE)，著作權所有人為 Yi-Hu-Yueh。

- **非商業用途**：遵守授權條款即可使用、研究、修改及分享。
- **商業用途**：必須事先取得著作權人的書面同意，並簽訂商業授權及分潤協議；包括收費販售、商業營運，以及替付費客戶製作遊戲等用途。
- **不強制公開原始碼**：修改版本可以保持私人，不因使用或修改而必須公開原始碼。
- **散布條件**：須隨附完整授權、保留著作權及相關聲明；分享修改版本時須標示已修改，並遵守原授權條件。

此為自訂的非商業授權，並非 OSI 認可的開源授權；完整條款以 [LICENSE](LICENSE) 為準。

