# 唱遊世界・民謠探索樂園

從恆春唱向世界。包含四大民謠主題、12 首歌曲、60 道基本探究題目、配對遊戲、學習護照與教師出題。

## GitHub Pages 發布

1. 解壓縮 ZIP，將 index.html、data.json、README.md 三個檔案上傳至 folk-song 儲存庫根目錄（不要只上傳 ZIP）。
2. 點選 Commit changes（提交變更）。
3. 進入 Settings（設定）→ Pages，Source 選 Deploy from a branch，Branch 選 main、資料夾選 / (root)，按 Save。
4. 等待部署完成，於 Pages 查看網站網址。

## 編輯教材

在 GitHub 開啟 data.json，點選鉛筆圖示編輯。每筆歌曲包含 category（分類）、title（歌名）、where（地區）、who（人物或族群）、when（演唱或學習時機）、what（內容特色）、how（學習方式）。保留 JSON 的雙引號及逗號格式。網站依五個欄位產生選擇題及隨機選項。請保留既有歌曲順序，以免本機學習紀錄對錯歌曲；新增歌曲請加在末尾。教材為示範，正式教學前請核對文化與歷史內容。

## 使用限制

學習紀錄及教師新增題目僅儲存於目前瀏覽器，並非全班共用資料庫。教師出題沒有登入權限。未包含音樂播放、學生帳號或雲端成績管理。直接雙擊 HTML 時若瀏覽器阻擋 JSON 讀取，會使用內建教材；GitHub Pages 上會優先讀取 data.json。
