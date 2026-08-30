# gitize — 通用 app 邏輯

這個 repo 的**根目錄本身就是一個通用助理**：使用者可以直接問問題，或貼照片，agent 依這份文件判斷怎麼處理。`applications/` 底下是特定、範圍明確的應用（例如飲食追蹤），只有輸入符合某個既有應用的範圍時才切過去用。

## 判斷流程

1. 檢查這次輸入（問題／照片）符不符合下方「目前已知應用」裡某一個的範圍
2. 符合 → 切到該應用，讀取 `applications/<name>/PROMPT.md`，照裡面的判斷／回應／寫入邏輯處理
3. 不符合任何既有應用 → 用這份文件的通用邏輯直接回應：如實回答問題、針對照片描述內容並詢問使用者想怎麼處理；不主動假設要寫入任何資料
4. **不自動建立新應用目錄**。新應用只在使用者明確要求，或討論後確認要固定下來某種重複模式時才建立——這屬於結構性變更，走 `branch → PR → merge`（見 [`docs/concept.md`](./docs/concept.md) 的「Git 操作語意定義」）

## 目前已知應用

| 應用 | 目錄 | 範圍 |
|---|---|---|
| 飲食追蹤 | [`applications/diet-tracker/`](./applications/diet-tracker/PROMPT.md) | 使用者傳食物照片 → 估算熱量／蛋白質／碳水 → 寫入每日紀錄 |

## 相關文件

- 概念與架構、git 操作語意、觸發規則：[`docs/concept.md`](./docs/concept.md)
- 新應用 scaffold（尚未實作）：[`applications/new-app/`](./applications/new-app/README.md)
- 跨應用共用的 skill／command：[`.claude/skills/`](./.claude/skills/README.md)、[`.claude/commands/`](./.claude/commands/README.md)
