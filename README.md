# Catch-Quotation Batch Test

2026-11-20 update: preserve leading-zero serials in spreadsheet output, add one-click copy of parsed data after CSV export, and strengthen selected-file highlighting. See README.txt for deployment and test instructions.


## 2026-11-20 更新
- 工具列「複製判讀資訊」更名為「複製單筆內容」。
- 保留目前選取檔案的藍色底色、外框與左側識別條，移除「目前選取」文字標籤。
- 修正多筆維修表格逐列擷取：支援含底線與連字號的機器品號，並將客戶維修單號區塊中的型號依列對應，避免第五筆 Sewoo 遺漏。
- 驗收案例：SR 3979708、3979706、3979704、3979702、3979700，五筆檢測說明皆須分別擷取。


## ZIP 檔案命名

- 每日第一版：`Catch-Quotation - YYYYMMDD.zip`
- 同日第二版、第三版依序為 `_2`、`_3`。
- ZIP 解壓縮後的根資料夾名稱為 `Catch-Quotation`，縮短路徑。
