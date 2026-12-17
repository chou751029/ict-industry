# 2026-12-18 ICT 企業新聞與海外設廠追蹤

檢索窗口：2026-12-16 至 2026-12-18（Asia/Taipei；最近 48 小時）。依正式 49 家企業主名單執行 A 級及集團交叉搜尋，並輪替 B/C 級；另以中文、英文及德文、法文、日文、韓文母語詞執行全球開放式 ICT 製造與政策雷達。入庫前已開啟直接原文，核對標題、日期、發布機構與正文，並以原文 URL 比對兩個 Google 試算表新聞分頁與網站資料。

## 本次已驗證新增

### 49 家正式追蹤企業

1. **TSMC Announces Plan to Build and Operate an Advanced Semiconductor Fab in Texas**（台積電宣布在德州建置及營運先進半導體晶圓廠）｜英文／美國｜發布 2026-12-17｜[TSMC 官方直接原文](https://pr.tsmc.com/system/files/newspdf/attachment/292ba38fd62413d47da1c1c46f22f17c9b82ca3b/TSMC%20Announces%20Plan%20to%20Build%20and%20Operate%20an%20Advanced%20Semiconductor%20Fab%20in%20Texas%20%28E%29_final_wmn.pdf#page=1)。台積電正式公告在 Texas 州 Brazos County 投資約 226 億美元興建及營運採 2nm 製程的先進晶圓廠，預計直接創造逾 2,000 個高技術職缺與大量工程／間接職缺。公司已啟動購地、並透過多家供應鏈夥伴下訂客製化設備及長交期廠務零件、展開場外實體工作。公告未揭露產能、完工或量產時程、用電／用水、建照與供應商名稱；不得補推。美國 SOP 對應 Step 1 誘因／合規、Step 2 Texas 土地／電水／人才／交通、Step 3 設備及工程在地化與台美雙軌 TCO。

### 全球開放式 ICT 製造雷達

本輪未發現另一筆於窗口內、可直接核對且尚未以 URL 入庫的跨企業新增資料。

## 稽核與母語搜尋摘要

| 語言／區域 | 代表查詢 | 候選與結果 |
| --- | --- | --- |
| 中文／台灣 | `台積電 德州 設廠 2026年12月17日`、`AI伺服器 網通 海外設廠 2026年12月17日` | 僅台積電官方直接原文可入庫；其餘為轉載、既有 URL 或未揭露可驗證設廠細節。 |
| 英文／美國 | `TSMC Texas Brazos County advanced fab December 17 2026`、`Foxconn Wistron Pegatron factory expansion December 17 2026` | 驗證台積電官方 PDF；緯創 Fort Worth 二廠僅有民間資料，未有公司或政府原始施工／量產確認，未入庫。 |
| 德文／法文／日文／韓文 | `Halbleiter Fabrik Erweiterung 17. Dezember 2026`、`usine semi-conducteurs investissement 17 décembre 2026`、`半導体 工場 増設 2026年12月17日`、`반도체 공장 투자 2026년 12월 17일` | 命中多為窗口外、集合頁、付費牆或無法定位的轉載；無可新增直接原文。 |
| B/C 輪替與集團交叉 | `Acer ASUS HTC overseas manufacturing`、`CHT Taiwan Mobile Far EasTone data center`、`鴻海 建漢 鴻準`、`仁寶 智易`、`緯創 啟碁`、`佳世達 明泰 仲琦`、`聯發科 達發` | 未發現窗口內且未入庫的直接原文；同一原文僅以 URL 入庫一次。 |

候選共 15 筆；已驗證新增 1 筆；排除 11 筆（既有 URL／同事件轉載、窗口外、集合頁、首頁、付費牆或無法定位正文）；待人工複核 3 筆。

## 新據點評估與待人工複核

1. 台積電 Brazos County 案的建照、環評、取水／回收水、ERCOT 接電、施工發包與量產時程。
2. 台積電設備及長交期廠務零件之供應商名單、在地化比例與交期。
3. 緯創 Fort Worth D2 改建案的 Texas 政府登記、施工進度、設備進場、就業與客戶量產確認。

## 寫入、網站與品質檢查

- Google 試算表「新聞追蹤」新增 **1** 列；「ICT產業新聞」新增 **0** 列。原文 URL 已先跨兩分頁與網站資料比對。
- 網站「近期 ICT 產業新聞」新增 **1** 筆，按發布日置頂；因台積電屬主名單企業，將同步到其企業新聞時間軸與「企業海外設廠訊息」。
- `node --check`、內嵌新聞資料 URL 去重與主名單 49 家數量檢查均通過；響應式 CSS 已設定 `html, body` 最大寬度與 `overflow-x: hidden`。受本機瀏覽器安全政策限制，無法以 `file:` URL 實際開啟 390px 視窗，待 GitHub Pages 發布後再以 HTTPS 進行視覺複核。
