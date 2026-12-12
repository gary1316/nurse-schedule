# nurse-schedule
For nursing teachers scheduling their timetables

## 更新（2026-12）
- 考試／Coaching 時段規則真正執行（AOM 10:00/16:00、AT 08:30–10:30、HFPE 考試固定時段、HFPE Coaching 08:30–16:30），儲存失敗會顯示原因。
- Coaching 分第 1／2 次，排考試前須完成兩次同類型 Coaching；學生頁分開顯示 Coaching 1、2 同考試進度。
- 跨醫院活動之間須預留 1 小時交通；Weekly Visit 只計本身、每次最少 15 分鐘，目標次數可在設定調整。
- CSV 更表匯入加預覽確認、逐行報錯；學生加實習開始日期同分科考試成績；活動可填地點、Meeting 大會／細會、Zoom 連結。
- 時間表搜尋、隱藏週末、匯出本週 .ics、實習快完結提示、記住上次分頁。
- 每名學生只做一種類型（AOM／AT／HFPE）：學生可設定 Coaching／考試類型，進度只顯示該類型，排錯類型會被攔截；舊學生未定類型時會由現有活動推斷。
- 考試不合格會開新一輪重新 Coaching 1、2 再考試（可多輪，合格後停）；考試活動可填合格／不合格，進度顯示目前輪次。學生 Coaching／考試類型可後補，未定時由活動推斷。
- 所有確認／提示改用自訂彈窗（取代原生 confirm/alert），刪除學生、刪除活動、複製上一週等在 in-app browser 同 PWA 都會顯示確認畫面。
