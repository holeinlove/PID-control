# 迭代與驗收紀錄

本文件的一、二節保留原附件的需求歷史；其中的「原型通過」與使用者確認不代表本次正式 HTML 的驗收。三節起為 2026-10-13 新成品的實際測試紀錄。

## 一、已發生的需求迭代

下表根據本次實際對話整理，不是虛構的開發歷史。

| 階段 | 使用者回饋／需求 | AI 修改與設計決策 | 已有驗證／限制 |
|---|---|---|---|
| 需求釐清 | 用倒單擺教 PID，能調參並看控制波形 | 區分增益與 P/I/D 輸出；選用移動小車與末端重心 | 設計討論 |
| 控制目標修正 | 控制重心，允許左右移動，不要求回中央，先忽略重量 | 採速度指令 PID；不加小車位置控制；重心相對支點回授 | 確認方向與速度指令不是施力 |
| 第一版原型 | 一鍵平衡、重心在末端、能重設下垂 | 建立可操作對話內原型；獨立起擺再交給 PID；預設 6/12/1 | 直立偏 6°、下垂起擺、短暫干擾的 30 秒數值測試通過 |
| 干擾與教學 | 手動速度至少 3；下垂重設 PID 歸零；平衡時不要建議；加入圖文公式 | 上限提高 3；加入以時間窗判斷的回饋、P/I/D 圖解 | 數值測試、回饋分支、UI 回呼測試；不是完整瀏覽器視覺驗收 |
| 控制流程修正 | 不要開始鈕；重置全零下垂；重新開始保留參數；越界自動重跑 | 三按鈕、兩種初始姿態、本輪快照、越界清空動態並重跑 | 測試全零重置、保留参数、左右越界、兩種姿態、積分／波形／按鍵清除 |
| 使用者確認 | 「好，已符合我的結果」 | 將已確認原型整理成規格 | 使用者确认功能方向 |
| 評分與命名修正 | 依 9～10 分標準改善規格，可用 Markdown／圖片；HTML 指定檔名 | 建立本規格、UI SVG、驗收矩陣與紀錄；具名主檔＋同內容 index 入口 | 本次交付文件，不宣稱最終網站已部署 |

## 二、既有測試與新成品的界線

原型測試不能證明其他 AI 依規格生成的程式也正確。新成品需重新跑所有適用验收，尤其視覺、輸入、數值取樣、精確 2 秒判定與部署。規格補充了初版需要正式化的細節，不可直接把原型片段改副檔名就當完整交付。

已觀察到：強手動干擾後擺桿可能回到直立，但小車持續移動而越界。最終需求將此情況改為自動重跑；不是用位置控制消除漂移。

## 三、本次正式實作與測試環境

- 日期：2026-10-13（Asia/Taipei）。
- 正式主檔：`PID control Cart-Pole.html`。`index.html` 由主檔複製，未獨立維護。
- 本次工作目錄原為網路分享，但此環境無法存取；交付改存本次聊天本機可寫入目錄的 `pid-control/`。
- 瀏覽器：Chrome 155.0.8059.40（Windows）。Node.js v24.19.0、Playwright。沒有宣稱其他瀏覽器已測。
- 離線實測採 file: URL 與瀏覽器 offline 模式；不是只有檢查原始碼沒有外部連結。
- 總結：A01～A24 全部完成指定範圍驗收。23項本機驗收與A22部署後線上驗收分開記錄；Chrome以外瀏覽器、實體手機仍未宣稱測試。
- 本次原始規格第7節公式未更換。場景與圖表只讀模擬結果，正常控制流程不會直接修改角度來扶正擺桿。

## 四、本次迭代與真實修正

| 日期／版本 | 發現或需求 | 修改／處理 | 實際測試結果 |
|---|---|---|---|
| 2026-10-13 / 模型先行 | 必須先驗證速度 PID 與獨立起擺 | 寫純模型：半隱式 Euler、dt=1/240、條件積分、切換預置積分 | down/near 各30秒均穩定；下垂約2.270833秒切PID，不改控制常數 |
| 2026-10-13 / 正式單檔 | 介面必須可離線且資料真實 | 將已測模型原樣內嵌，加入狀態/表單/三按鈕/鍵盤/觸控/波形/圖文教學 | 從正式HTML再擷取模型驗證；不是引用原型通過紀錄 |
| 2026-10-13 / 版面與操作 | 320px可用、手動與控制輸出不可混淆 | 響應式堆疊、44px以上按鈕、示意比例、分列 raw/受限指令/實際車速 | 三尺寸DOM斷言與真實截圖通過；未以參考SVG當測試證據 |
| 2026-10-13 / 背景測試修正 | 首次用Page.setWebLifecycleState(frozen)未使頁面隱藏，模擬時間仍增長 | 調查工具預設Emulation.setFocusEmulationEnabled，改為獨立Chrome + noDefaults，實際切分頁 | 原測試失敗保留在browser-tests-initial.json；正式背景實測hidden=true時間不變，返回不追算 |
| 2026-10-13 / 測試工具啟動 | 獨立Chrome首度CDP連線逾時 | 增補隔離測試Chrome啟動旗標--no-sandbox/--disable-dev-shm-usage，未改HTML控制邏輯 | 背景測試可執行並通過；profile為測試獨立暫存 |
| 2026-10-13 / 證據製作 | 預設Python無Pillow | 使用Codex提供的Python依賴生成真實截圖序列GIF與裁切，未生成虛構畫面 | GIF來自45張實際瀏覽器畫面，讀值另存JSON；完整截圖仍保留 |
| 2026-10-13 / 完整回歸 | 加驗 near 30秒、真實多點touchCancel、重跑迴圈與長影格上限 | 擴充真實瀏覽器測試，重跑測試；未變更應用模型 | 最終瀏覽器測試全部通過；完整結果見browser-tests.json |
| 2026-10-13 / 錄製視窗修正 | 初次錄製視窗只涵蓋部分波形高度 | 將錄製視窗提高到1280px，依原比例製作GIF並單獨重跑干擾錄製 | 操作按鈕、模型與兩張波形可同時檢視；browser-recording-tests.json通過，實際畫面序列更新 |
| 2026-10-13 / 耐久與交付 | 5分鐘不能用加速模擬替代；部署不可未核准即執行 | 真實等待310秒，讀取陣列/RAF/錯誤；產生index及雜湊，上傳前僅唯讀查GitHub | 真實測試通過；GitHub預設main、空儲存庫、Pages未啟用；未push或發布 |

測試 fixture 說明：兩側邊界、下垂誤判、精確時間窗、受限／震盪回饋的部分測試會在測試程式中指定物理狀態或觀察樣本，以覆蓋特定條件。這些數值不是畫面假資料；正常應用沒有測試 fixture、預錄動畫或直接扶正操作。30秒穩定、全零失敗、310秒耐久與干擾GIF皆是實際積分／操作結果。

## 五、A01～A24 驗收矩陣

所有證據均位於 `evidence/`，唯本文件、上傳清單與測試說明除外。

| ID | 結果 | 操作與實際觀察 | 證據 |
|---|---|---|---|
| A01 | 通過 | 首次 file: 開啟，PID 0/0/0、V=3、下垂待機，t=0。 | initial-1280.png；browser-tests.json |
| A02 | 通過 | 實際點擊重置；PID/V 全零、下垂、x/v/ω/z/t/曲線/次數清空、停止。 | browser-tests.json |
| A03 | 通過 | UI 保留 7/13/1.2、V=1.4 並重跑兩次；純數值對相同初始條件逐位數值一致。 | browser-tests.json；numerical-tests.json |
| A04 | 通過 | 一鍵平衡套用 6/12/1，保留 V=1.7；另測 V=0 不被提高；僅三個主按鈕。 | browser-tests.json |
| A05 | 通過 | 下垂、無干擾，純數值與瀏覽器各跑滿 30 模擬秒；2.270833 s 切換 PID，無越界／失敗，最後穩定。 | numerical-tests.json；balanced-down-30s.png；browser-tests.json |
| A06 | 通過 | 直立偏 6° 直接 PID，純數值與瀏覽器各跑滿 30 模擬秒，無越界／失敗，最後穩定。 | numerical-tests.json；balanced-near-30s.png；browser-tests.json |
| A07 | 通過 | 鍵盤左右／雙按／放開斷言；320px 真實 CDP touchStart 雙點及 touchCancel；長按不累加。 | browser-tests.json；numerical-tests.json |
| A08 | 通過 | PID 階段 V=3，實際鍵盤起步、放開、換向，錄製 45 幀；偏移與波形改變，速度不超過 ±4。 | manual-disturbance.gif；disturbance-measurements.json；numerical-tests.json |
| A09 | 通過 | V=0 有就地提示且手動貢獻為 0；PID 仍移動小車，一鍵平衡保留 V=0。 | browser-tests.json；numerical-tests.json |
| A10 | 通過 | 左右邊界使用 x=±7.99999、v=±4 的明示測試 fixture 觸發真實一步積分；快照、資料、按鍵及次數均符合；長跑另自然重跑5次。 | browser-tests.json；numerical-tests.json；endurance-tests.json |
| A11 | 通過 | UI 啟動 near 後只改選單 down；邊界 fixture 仍以 near 重跑，手動重新開始才採 down。 | browser-tests.json |
| A12 | 通過 | 下垂 e≈0、y=-1 不判成功；額外測試短於完整2秒及当前角速度不符不得成功。 | numerical-tests.json |
| A13 | 通過 | 非預設 7/13/1.2 數值與 UI 均達穩定；回饋僅顯示已穩定，不要求換預設。 | nondefault-balanced.png；browser-tests.json；numerical-tests.json |
| A14 | 通過 | 起擺／手動中與剛放開／改參數不足2秒分支；另以明示回饋 fixture 檢查受限、震盪與無法唯一診斷。 | numerical-tests.json；browser-tests.json |
| A15 | 通過 | 全零 PID、near 初始，自然在約0.966667秒失衡；回饋說明無修正且不足完整2秒，不假稱時間窗完整。 | zero-gains-failure.png；numerical-tests.json；browser-tests.json |
| A16 | 通過 | 空白、非數字、NaN、Infinity、超界數值之驗證；UI 空白/超界阻止重跑並保留有效值；欄位內方向鍵不控制車。 | numerical-tests.json；browser-tests.json |
| A17 | 通過 | 逐筆比對 P=Kp·e、D=Kd·de、raw=manual+P+I+D；候選 I 與拒絕後 z 分開；30Hz、12秒、最多360筆。 | numerical-tests.json |
| A18 | 通過 | 角度自然超過1.05 rad停止，時間與曲線保持；修改／一鍵平衡可啟動新一輪。 | browser-tests.json；numerical-tests.json |
| A19 | 通過 | 實際滑鼠 capture／外部放開；真實觸控取消；blur；隔離瀏覽器實際背景切換；250ms長影格最多追算0.05s；20次重置／重跑仍單一RAF。 | browser-tests.json；visibility-tests.json（首次失敗測試另保留） |
| A20 | 通過 | 320/768/1280px 完整截图與 DOM 斷言均無水平溢出；所有按鈕高寬≥44px；逐圖檢視文字、圖解與操作。 | layout-320.png；layout-768.png；layout-1280.png；browser-tests.json |
| A21 | 通過 | Chrome context offline 下直接 file: 開啟／重新載入主檔，模擬、4幅內嵌SVG、教學可用；外部請求0，錯誤0。 | browser-tests.json；numerical-tests.json |
| A22 | 通過（線上） | 2026-10-13T16:01:34.025+08:00；Pages根網址及具名HTML均HTTP 200，首次待機、起擺→PID→穩定、全零重置、方向干擾皆通過；兩網址與本機HTML SHA-256一致。 | browser-tests.json的onlineAcceptance；hashes.json；線上截圖在本機交付ZIP |
| A23 | 通過 | 實際連續運行約310.36秒，5次自然重跑，取樣陣列上限360，待執行RAF始終1，控制台錯誤0。另有300模擬秒測試。 | endurance-tests.json；endurance-310s.png；numerical-tests.json |
| A24 | 通過（交付） | 36個核准路徑已上傳main；規格、應用、歷史與新驗收證據對應，核准／實際應用commit／公開網址已補齊；線上截圖另放本機交付包。 | 本文件；upload-manifest.json；Git提交紀錄 |

數值測試：20 個斷言案例全部通過。最終瀏覽器測試：18 組全部通過。耐久測試另立紀錄，真實經過 310.363 秒，非加速時鐘。

## 六、檔案與雜湊

- `PID control Cart-Pole.html`：正式應用，CSS／JavaScript／SVG全部內嵌。
- `index.html`：主檔逐位元複本，GitHub Pages入口。
- `PID-control-Cart-Pole-spec.md`：原規格原樣保留。
- `ui-reference.svg`：原配置參考原樣保留，應用不依賴它。
- `ITERATION-AND-ACCEPTANCE.md`：本文件，保留需求歷史與本次真實測試。
- `tests/`：可重跑數值、瀏覽器、真實耐久、背景切換及證據整理腳本與說明。
- `evidence/`：實際測試JSON、截圖與操作GIF。初次失敗測試也保留。
- `upload-manifest.json`：準備上傳的逐檔名、bytes、SHA-256與部署範圍；manifest本身也在核准範圍。
- 原始45張干擾PNG留在本機 `evidence/disturbance-frames/`；核准清單以GIF與量測JSON為準。

主檔與index的SHA-256（相同）：

`251b5596c2ec9cc678de38a12d476fa78572314d301c24148c22eaef42fdf52c`

## 七、已核准的GitHub上傳與發布紀錄

- 使用者明確核准訊息：「好，幫我發布」。核准紀錄時間：2026-10-13T15:56:58.314+08:00（Asia/Taipei；紀錄時間，非推定訊息發送时间）。
- 核准範圍：原清單36檔上傳main，啟用main根目錄GitHub Pages，完成線上驗收與交付紀錄。沒有新增Actions工作流程，未擴大遠端檔案清單。
- 發布帳號：holeinlove。官方Git Credential Manager登入成功，已確認對指定儲存庫具有push/admin權限；未將憑證写入成品或紀錄。
- 目標儲存庫：<https://github.com/holeinlove/PID-control>。
- 目標分支：main。上傳前唯讀檢查為空儲存庫且Pages未啟用；本次無覆蓋其他既有作品。
- 應用程式實際commit：`3878a3208001945f08af935d48281f593db097d6`（Build offline PID Cart-Pole teaching lab with verified tests）。
- 首次Pages部署：GitHub API status=built；build commit為上述應用commit；2026-10-13T07:59:03Z（臺灣15:59:03）完成，build error.message=null。
- Pages來源：main分支根目錄，legacy branch build。之後對該來源的push會自動重建發布。
- 公開根網址：<https://holeinlove.github.io/PID-control/>。
- 具名HTML網址：<https://holeinlove.github.io/PID-control/PID%20control%20Cart-Pole.html>。
- A22實測時間：2026-10-13T16:01:34.025+08:00；Chrome 155.0.8059.40。根網址1280px、具名網址320px均通過實際操作與無水平溢出檢查。
- 兩份線上HTML各38,599 bytes，SHA-256均為`251b5596c2ec9cc678de38a12d476fa78572314d301c24148c22eaef42fdf52c`，與已驗收本機主檔相同。上傳與發布沒有修改物理、控制模型或介面程式。
- 兩頁首次開啟均為PID=0、V=3、下垂待機；一鍵平衡實際起擺，在約5.35模擬秒觀察到穩定；重置全零待機；V=1的方向干擾造成真實速度與偏移變化。
- 兩頁應用JavaScript pageerror均0。根頁瀏覽器額外請求`https://holeinlove.github.io/favicon.ico`回404（已記錄實際資源URL）；這是瀏覽器預設網站圖示，應用不依賴它，不屬模擬／教學資源失敗。沒有把這條訊息偽記成不存在。
- 線上驗收結構化資料已補入原核准檔案`evidence/browser-tests.json`的`onlineAcceptance`。
- 真實線上截圖`evidence/online-root.png`與`evidence/online-named-320.png`保存於本機最終交付ZIP；為維持原核准36檔範圍，未新增這兩個遠端路徑。
- 本次後續提交僅補齊核准／部署／線上驗收紀錄與相應雜湊，HTML內容不變；文件提交的實際commit見Git歷史與最終交付訊息。

## 八、交付狀態與測試範圍

指定工作已完成：36檔上傳、Pages公開發布、A01～A24驗收及真實紀錄。沒有尚待核准的既定發布步驟。

本次測試範圍為Windows Chrome與320px觸控模擬；其他瀏覽器、實體手機未做相容性測試，不宣稱所有裝置通過。


## 九、跨電腦分享與可攜式交付修正（v1.2）

- 本次使用者明確授權：「幫我重做，並且更新github」，並補充「你的規格書也要進行更改」。授權範圍：修正 HTML 交付、公開下載入口、對話 HTML、離線包與規格；推送 main 會觸發既有 Pages 重建。
- 遠端已有完整應用。此次保留物理模型與介面控制程式，不以早期原型覆寫；修正可公開取得的交付與下載方式。
- 增加 HTML 下載、downloads.html、對話 HTML 與 ZIP；對話最新附錄採獨立應用快照，歷史訊息不改寫。
- 規格升為 v1.2，增加 A25～A29 跨目錄禁網、真實下載、ZIP、公開入口驗收。
- Chrome 155.0.8059.40 隔離目錄禁網測試通過；三個 HTML 單独開啟操作，應用下載後可運行，對話搜尋、圖片及內嵌應用可操作，320px 無溢出。JavaScript 錯誤 0、HTTP 請求 0，見 evidence/portability-tests.json。
- 此為同一電腦隔離測試，不宣稱在第二台實體電腦實測。物理與主要 UI script 正規化換行後與既有版本完全一致。
- 發布後結果見 evidence/portable-online.json；未驗證前不宣稱上線。


## v2.0 本機實作與驗收（2026-11-28，Asia/Taipei）

本章為新測試，前方歷史不代表本版通過。基準 main commit：59526df1f0169b3877e5640f04d82725ee76e642；本機分支 v2-single-page。測試對象以 evidence/v2.0/source.json 的 SHA-256 固定；測試時為未提交工作樹。Windows、Node v24.22.3、Chrome 157.0.8103.80，桌機 1280×800／1440×900，窄螢幕 320×800／768×900。沒有實體手機或真人教學研究。

先在隔離 baseline clone 重跑原數值、瀏覽器及離線測試，結果保存在 baseline.json；其中舊腳本硬編碼日期不代表本次日期。新物理 script 正規化 LF 的 SHA-256 與 baseline 完全一致，沒有替換控制模型或直接扶正。

真實迭代：初版視覺審閱後加寬修正數值欄；教學範例在模擬區已捲出畫面時返回實驗區。第一次新瀏覽器測試飽和案例失敗，原因是測試只改 lab.p、未同步輸入欄位，start 驗證讀回舊值；修正測試設置 syncFields()，沒有更動物理。失敗報告 browser-first-run.json 保留，重跑全部通過。UNC Node 套件搜尋問題透過測試目錄 package.json 邊界處理，不是應用依賴。

### 本機驗收矩陣

| ID | 狀態 | 真實結果／範圍 |
|---|---|---|
| V2-01 | PASS | 預設與桌機首屏 |
| V2-02 | PASS | 圖文與步驟內容審閱；真人理解／學習時間未測 |
| V2-03 | PASS | 無 PID 自然倒下 0.967 模擬秒 |
| V2-04 | PASS | near 推薦值 30 模擬秒；首次平衡 2.771 秒 |
| V2-05 | PASS | 三項獨立變更軌跡不同 |
| V2-06 | PASS | 開始、重新開始、推薦值、重置生命週期 |
| V2-07 | PASS | V=0/1/3；方向／放開／同按，數值回歸 |
| V2-08 | PASS | down 30 模擬秒；首次平衡 5.238 秒 |
| V2-09 | PASS | 非預設平衡、診斷優先序與完整觀察窗 |
| V2-10 | PASS | 實際輸出、共用刻度、飽和候選積分 |
| V2-11 | PASS | 三倍率相同步數完全相同；各 2 秒牆鐘對照 |
| V2-12 | PASS | 非法值／焦點／取消事件／失焦；實際背景分頁凍結 |
| V2-13 | PASS | 左右邊界注入測試快照；非預錄模擬 |
| V2-14 | PASS | 320/768/1280/1440 截圖、滑桿與範例；瀏覽器模擬非實體手機 |
| V2-15 | PASS | 收合仍取樣，展開波形公式 |
| V2-16 | PASS | 兩主檔隔離離線開啟與操作，內容一致 |
| V2-17 | PASS | 實際 HTML 下載重開；ZIP 與對話另見 portable.json |
| V2-18 | PASS | 真實牆鐘 310.553 秒；手動重跑 2 次；最大樣本 360 |
| V2-19 | NOT RUN | 待新核准後發布、線上操作與雜湊驗證 |
| V2-20 | PARTIAL | 本機文件齊備；公開新版連結及正式截圖待測 |

### 可重現命令與證據

在專案根目錄執行，PID_PLAYWRIGHT 指向已安裝的 Playwright 模組（測試工具，不是網站依賴）：

```powershell
node tests/numerical.cjs
node tests/browser-v2.cjs
node tests/visibility-v2.cjs
node tests/endurance-v2.cjs
node tests/portable-v2.cjs
```

結構化結果位於 evidence/v2.0：numerical-regression.json、browser.json、visibility.json、endurance.json、portable.json。邊界與診斷分支使用明確標示的測試 fixture；30 秒物理案例使用固定步數快轉，並非牆鐘 30 秒。耐久測試獨立使用超過 310 秒真實等待。取消事件為合成事件檢查，實際 Chrome 背景分頁測試未覆寫 visibility 屬性。

截圖 home-desktop.png、mobile.png、layout-768.png、layout-1280.png、layout-1440.png、no-pid-failed.png、pid-balanced.png、advanced-waveforms.png、endurance.png 均為本機真實瀏覽器截圖；ui-reference.svg 是概念圖。

### 舊驗收遷移對照

| 舊 ID | v2 對應／處理 |
|---|---|
| A01、A02、A04、A26 | V2-01、06、14：覆蓋舊全零下垂／一鍵平衡標籤，採新 near 與開始鈕 |
| A03 | V2-06：保留參數重跑與確定性 |
| A05、A06 | V2-04、08：兩起始姿態 30 秒 |
| A07、A08、A09 | V2-07、12：手動、V0、強干擾 |
| A10、A11 | V2-13：雙邊界、快照與清除 |
| A12、A13、A14、A15 | V2-03、09：失敗／平衡／診斷 |
| A16 | V2-12：非法輸入 |
| A17、A18 | V2-10、15：真實波形／輸出與保留資料 |
| A19、A20 | V2-12、14：背景與窄螢幕 |
| A21、A22 | V2-16、19：本機獨立 HTML 已測；公開新版待測 |
| A23 | V2-18：真實五分鐘及有界資料 |
| A24、A25 | V2-02、20：文件與教學審閱；部署部分待核准 |
| A27、A28、A29 | V2-16、17、19：下載、離線包與公開檔案；線上新版待測 |

原 browser.cjs／visibility.cjs／endurance.cjs／portability.cjs 保留為歷史，不再使用已失效 selector 判定新版失敗；新版同類腳本如上述。numerical.cjs 保留原斷言，僅調整新報告路徑／日期。未刪除歷史證據。

### 發布狀態

本機完成／發布待完成。v2.0 沒有 push、沒有遠端寫入、沒有觸發 Pages。現有 Pages 是 main 根目錄；核准後 push 會自動發布。新版本須重新核准，歷史的「好，幫我發布」不是本版授權。作業文字 SUBMISSION-v2.0.md 保留身分及正式截圖欄位，沒有代為提交課程。


### v2.0 已核准發布與線上驗收（2026-11-28）

本節更新前節當時的待發布狀態。使用者明確核准正式版上傳、Pages 發布、線上驗收及截圖紀錄。正式程式 commit：fc2928044e12ea39d8dab5fc4a96f34710967540。Pages main / 建置成功；沒有修改 Pages 設定或 force push。

V2-19 PASS：根網址、index、具名 HTML、下載中心、對話與 ZIP 均 HTTP 200，逐一 SHA-256 與本機一致。正式網站推薦 PID 真實運行 30 秒牆鐘後仍平衡，無重跑、無 JS 錯誤；實際模擬時間 29.941666666665288 秒。1440×900 首頁與平衡截圖、320×800 窄螢幕截圖保存於 evidence/v2.0/online-*.png。

V2-20：文件與作業文字補上正式網址及真實截圖；身分欄位仍由使用者填寫，未代交課程。首次提交因新 clone 沒有 Git 作者設定而失敗，沿用既有 Codex 提交身分、僅該命令指定後成功。此工具問題未改動應用。

已發布網址：https://holeinlove.github.io/PID-control/。線上驗證命令 node tests/online-v2.cjs；結果見 online.json 與 deployment.json。補交證據與同步 ZIP 會再次觸發 Pages，最後確認建置 commit 及公開內容一致。
