# applications/diet-tracker

第一個實際 gitized app：飲食追蹤。手動實作，不求通用（見 [`docs/concept.md`](../../docs/concept.md) 的「目前待設計 / 下一步」）。

由 repo 根目錄 [`CLAUDE.md`](../../CLAUDE.md) 的通用邏輯判斷輸入符合這個應用的範圍後，切換過來使用。

## 流程

1. 使用者傳一張食物照片（可搭配文字描述份量）給 Claude app
2. Agent 讀取 [`PROMPT.md`](./PROMPT.md)，估算熱量、蛋白質、碳水
3. Agent 找到（或建立）對應的月資料夾與當日檔案，附加一筆紀錄
4. 直接 `commit + push`（依 `docs/concept.md` 的分類，飲食紀錄屬於「高頻、低風險」資料寫入，不走 PR）

## 資料結構

```
records/
  2026-08/                  # 一個月一個資料夾（YYYY-MM）
    2026-08-14.md           # 一天一個檔案（YYYY-MM-DD.md）
    2026-08-15.md
  2026-09/
    ...
```

不存原始照片，只存估算結果（避免 repo 膨脹、避免圖片隱私資料進 git history）。

## 檔案格式

每日檔案是 Markdown 表格，範例見 `records/2026-08/2026-08-14.md`。欄位包含估算依據與信心度，方便事後回頭校正。

## Commit 訊息慣例

```
diet: <食物名稱簡述> (<日期> <時間>)

估算依據：<份量判斷、參考基準等>
信心度：高/中/低
```

把判斷依據留在 commit message 裡，呼應 `docs/concept.md`「設計光譜」一節提到的：直接 push 時要把估算依據留下來，方便事後複核校正。
