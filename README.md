# MoodTune 專案資料

## 專案網址
https://112303080-eng.github.io/MoodTune.completed/

## GitHub Repository
https://github.com/112303080-eng/MoodTune.completed

## 專案簡介
MoodTune 是一個以音樂陪伴日常情緒的互動式網站。使用者輸入當下的心情文字後，網站透過關鍵字比對判斷情緒類型，並從歌曲清單中推薦歌曲。

## 目前網站功能
- 心情文字輸入與關鍵字情緒分類
- 依照情緒分類推薦歌曲
- YouTube 歌曲搜尋連結
- 歌曲收藏
- Mood Diary 心情日記
- 最近七天心情統計
- 心情日記 CSV 匯出

## 專案檔案
- `index.html`：網站本體，包含 HTML、CSS 與 JavaScript。
- `songs.csv`：歌曲資料整理表，欄位包含歌曲名稱、歌手、情緒分類、顯示圖示及 YouTube 搜尋連結。

## 重要實作說明
目前線上版 `index.html` 的歌曲清單仍直接寫在 JavaScript 的 `SONGS` 陣列中；本資料夾的 `songs.csv` 是依照目前網站既有歌曲資料挑選整理的獨立資料表，尚未被線上網站程式讀取。若要讓網站改成從 CSV 載入歌曲，還需要另外修改 JavaScript 載入流程。

網站的情緒分析目前是簡易關鍵字比對，並非連接外部 AI 模型或心理診斷工具。心情日記與收藏資料儲存在使用者目前的瀏覽器 localStorage，不會自動同步到伺服器。

## CSV 欄位說明
- `title`：歌曲名稱
- `artist`：歌手
- `moods`：適用情緒分類，多個分類以分號分隔
- `emoji`：網站歌曲卡片使用的圖示
- `youtube_search_url`：依歌曲名稱與歌手組成的 YouTube 搜尋網址

## 情緒分類代碼
- `happy`：開心
- `sad`：難過
- `anxious`：焦慮
- `angry`：生氣
- `relaxed`：放鬆
- `nostalgic`：懷念
- `calm`：平靜

## 使用方式
使用 Excel 或 Google Sheets 開啟 `songs.csv`，即可檢視與整理歌曲資料。上傳到 GitHub 時，請將 `songs.csv` 與 `README.md` 放在 `index.html` 同一層資料夾。
