繳交標題：[學校簡稱] [學號] [系級簡稱] [姓名] PID 控制互動實驗室

一、網站連結
新版正式網址：https://holeinlove.github.io/PID-control/
原始碼：https://github.com/holeinlove/PID-control

二、網站介面截圖
正式網站 v2.0 首頁截圖：https://holeinlove.github.io/PID-control/evidence/v2.0/online-home.png
平衡截圖：https://holeinlove.github.io/PID-control/evidence/v2.0/online-balanced.png
窄螢幕截圖：https://holeinlove.github.io/PID-control/evidence/v2.0/online-mobile.png
本機開發截圖：evidence/v2.0/home-desktop.png、pid-balanced.png、mobile.png。

三、規格說明
作品以沒有控制背景的初學者為對象，透過單頁圖文與真實小車倒單擺，學習 P（目前偏移）、I（累積偏移）、D（偏移變化速度）。桌機左側是教學，右側是實驗；窄螢幕依原理、實驗、範例排列。可比較無 PID 與推薦 PID、單項調參、方向干擾、0.25／0.5／1× 播放；進階區保留即時波形及完整模型公式。
原生 HTML/CSS/JavaScript 全部內嵌。P/I 範圍 0–40，D 0–10，手動速度 0–3 m/s。使用速度輸出 PID，末端集中質量模型，固定步長 1/240 秒。平衡要求 PID 階段、重心在上方，水平誤差小於 0.02 m、角速度小於 0.05 rad/s 持續至少 2 模擬秒，且當前仍符合。
本機實測無 PID 約 0.97 模擬秒倒下；推薦值 near 約 2.77 秒首次達成平衡，下垂起擺約 5.24 秒，兩者持續模擬到 30 秒仍平衡。數值快轉測試與真實五分鐘耐久測試分別記錄，沒有用預錄動畫或直接扶正。
完整規格：套件內 PID-control-Cart-Pole-spec.md；公開規格：https://holeinlove.github.io/PID-control/PID-control-Cart-Pole-spec.md

四、Vibe Coding 迭代過程
依使用者最新 v2.0 規格，將原先資訊較多的首頁改為單頁三要素與雙欄教學，新增滑桿、明確開始按鈕、教學範例連動、真實 P/I/D 指示及慢動作。Codex 保留原物理核心，先執行基準回歸再整合介面。實際修正包含教學範例回到實驗區的捲動與窄螢幕數值寬度；測試腳本初次飽和測試未同步欄位，修正測試設置後重測通過，原失敗紀錄保留。
測試及迭代詳見 ITERATION-AND-ACCEPTANCE.md 與 evidence/v2.0。已完成公開網站六個入口／檔案雜湊核對、推薦 PID 實際運行與正式截圖；未進行真人初學者研究，不保證評分。

提交前請自行填身分欄位、確認課程期限與是否接受提交，使用上列真實正式截圖。本檔提供可貼上文字，未登入或送出課程作業。
