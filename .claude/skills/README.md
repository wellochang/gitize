# skills

通用、跨 app 可重用的 skill（Claude 依情境判斷主動觸發的能力包）。

例如「判斷這筆輸入該不該走 PR review」這類 meta 邏輯。

應用專屬的邏輯放在 `applications/<name>/PROMPT.md`，不放這裡；這裡只收「多個應用都會用到」的共用能力。

格式：每個 skill 一個目錄 `<name>/SKILL.md`。
