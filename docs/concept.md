---
title: Gitize 概念與架構
date: 2026-08-14
type: concept
status: draft — 架構已定，skill/command 尚未實作
---

# Gitize

## 一句話定義

把一個 app 構想改造成「repo + AI agent」驅動的形式：repo 是資料模型與邏輯的載體，git 操作（commit / branch / PR）是寫入介面，聊天型 client（例如 Claude app）是輸入介面。

## 核心架構

```
使用者輸入（照片 / 文字，透過 Claude app）
        ↓
AI agent 讀取根目錄 CLAUDE.md（通用邏輯 + 應用路由表）
        ↓
符合 applications/<name>/ 某個既有應用範圍？
   是 → 切換讀取該應用的 PROMPT.md（判斷邏輯、資料格式）
   否 → 用 CLAUDE.md 的通用邏輯直接回應，不自動開新應用
        ↓
agent 依邏輯判斷內容、決定寫入位置與格式
        ↓
git 寫入（直接 commit/push，或 branch → PR → merge）
        ↓
repo 本身就是資料庫 + 應用邏輯 + 修改紀錄（audit trail）
```

三個角色缺一不可：
- **repo**：根目錄 `CLAUDE.md`（通用邏輯／應用路由）＋ `applications/<name>/`（特定應用的資料結構、判斷邏輯）＋ `.claude/skills`／`.claude/commands`（跨應用共用邏輯）
- **AI agent**（Claude Code / remote session）：runtime，讀 `CLAUDE.md` 與對應應用的 `PROMPT.md`、做判斷、執行寫入
- **git history**：唯一的資料庫，同時也是修改紀錄（不需要另外設計 audit log）

## 為什麼要這樣做

用 Claude app 當 client 上傳照片/文字，等於把「client + multimodal 輸入 + prompt 框架」外包出去：
- 不用寫 app、不用管 auth
- 不用串接任何 vision/LLM API
- 用 repo + skill 就能定義任意數量的「應用邏輯」，多個 app 之間互不干擾（各自獨立 repo）

**代價**：
- 沒有背景/被動觸發能力——每筆記錄都需要人主動開 session、手動輸入，不是真正意義上的自動化 pipeline
- 判斷準確度（例如照片估熱量）才是真正的瓶頸，架構本身不解決這件事
- 高頻小資料如果每筆都走完整 branch → PR → merge → 刪分支，流程偏重、延遲高

## 設計光譜：寫入該多重

不是所有寫入都該走同一套流程，實際上是個光譜：

| 模式 | 適合場景 | 代價 |
|---|---|---|
| 直接 commit + push | 高頻、低風險的資料寫入（例如每天多次的紀錄） | 沒有 merge 前的檢視機會，錯誤直接進 history |
| branch → PR → merge → 刪分支 | 低頻、需要人工複核，或結構性變更（例如改資料格式、改 skill 邏輯本身） | 流程重、延遲高，不適合高頻資料 |

折衷做法：agent 判斷「這筆資料該走哪一種」，或至少在直接 push 時，把判斷依據（估算份量、信心度等）留在 commit message 或記錄檔案裡，方便事後回頭複核與校正。

## Git 操作語意定義

把三種寫入模式的心智模型講清楚：

| 操作 | gitize 語意 |
|---|---|
| Commit | 一次資料寫入的最小單位——一筆記錄、一個狀態變化 |
| Push（直接到 main） | 高頻、低風險資料的即時生效，不需要審視過程 |
| Branch | 草稿區／尚未定案的狀態，通常搭配 PR 存在 |
| **PR** | **持續追蹤的筆記**——同一件事情隨時間演進，每次 commit／comment 是一次更新，PR 的存續期間 = 這件事「進行中」的狀態 |
| PR merge | 這條追蹤線正式收斂進正式紀錄，代表這件事告一段落（不一定是結束，只是確認了一個階段性結果） |
| **Issue** | **待辦事項**——尚未行動的計畫 |
| Issue close | 待辦完成，可用 commit message `closes #N` 讓「完成」這個動作本身也留在資料寫入的歷史裡 |
| Label | 額外維度的分類/狀態（例如 `status:draft`、`type:diet`） |
| PR/Issue comment | 不改寫原內容、只附加的漸進更新，適合「持續追蹤」但不想每次都改寫本文的情境 |

三種寫入模式對應的心智模型：
- **commit+push** = 事實（這件事發生了）
- **Issue** = 意圖（這件事該做但還沒做）
- **PR** = 過程（這件事正在被想清楚/做完的路上）

## 依應用類型的觸發規則（初步）

| 應用類型 | 觸發哪種操作 | 理由 |
|---|---|---|
| 高頻單筆紀錄（飲食、記帳、心情日誌） | 直接 commit+push | 每筆獨立、不需要跨筆關聯，PR 反而過重 |
| 待辦／提醒／購物清單 | Issue open/close | 天然是「未完成→完成」的二元狀態 |
| 長期主題追蹤（學習進度、專案狀態、健身計畫） | PR（先開，之後陸續 commit+comment 更新，告一段落才 merge） | 對應「思考流程/進度追蹤」的情境 |
| 結構性變更（改資料格式、改 skill 判斷邏輯本身） | branch → PR → merge，但屬於「改 repo 本身」而非「寫入資料」，是 meta 層而非 app 層 |

觸發判斷的關鍵訊號：**這筆輸入是不是「同一件事的後續」**。如果 agent 判斷得出「這是既有 PR/Issue 的延續」，就該去更新既有的那個，而不是每次都開新的——這是「direct push vs PR flow 判斷規則」待補的一部分（見下方待辦）。

## 與既有概念的關係

目前沒有單一公認的名稱對應「repo 為單位 + agent 驅動 + git flow 寫入」這整套組合，但它是幾個既有概念的交集：

- **GitOps**（infra/K8s）：「git 是唯一真相來源，狀態變更都透過 commit/PR 產生」——概念核心一致，只是把 reconciler 換成 AI agent
- **IssueOps**（GitHub 官方詞）：用 issue/PR 當自動化觸發介面——這裡是反過來，agent 先判斷再開 PR，merge 是「確認寫入」動作
- **Plain-text accounting / Docs-as-code**（如 beancount、org-mode + git）：純文字 + git history 當帳本/日誌，PR review 才 merge 進正式紀錄，精神一致，只是傳統上是人工記帳，這裡是 agent 記帳
- **Agent-as-CI-worker**：把 coding agent（Claude Code / Codex 等）當成 repo 的通用自動化執行者，不限於寫程式碼，是「coding agent 泛化」趨勢的一部分

## Skill 與 Command 的角色分工

- **Command**（`.claude/commands/*.md`）：使用者主動用 `/name` 觸發的明確動作
- **Skill**（`.claude/skills/<name>/SKILL.md`）：Claude 依情境判斷主動觸發的能力包，也可被明確呼叫，放在根目錄 `.claude/skills/`，是**跨應用共用**的能力
- **應用專屬邏輯**（`applications/<name>/PROMPT.md`）：不是 Claude Code 的 skill 自動觸發機制，而是由根目錄 `CLAUDE.md` 手動路由過去的純文字 prompt，範圍限定在單一應用內

「產生報表」「手動觸發歸檔」這類跨應用的明確動作適合做成 command；單一應用內的資料寫入判斷邏輯放在該應用自己的 `PROMPT.md`。

## repo 定位

`gitize` 這個 repo **根目錄本身就是一個通用 app**（見 [`CLAUDE.md`](../CLAUDE.md)）：使用者可以直接問問題或貼照片，agent 依 `CLAUDE.md` 判斷怎麼處理。

- `docs/`：通用概念文件（本檔案）
- `applications/<name>/`：範圍明確的特定應用（例如飲食追蹤），符合觸發條件時才從根目錄邏輯切換過去
- `applications/new-app/`：新應用的 scaffold 樣板（尚未實作）
- `.claude/skills`／`.claude/commands`：跨應用共用的能力

新應用不會自動產生——只在使用者明確要求，或某種重複模式被確認要固定下來時才手動建立，這本身是結構性變更，走 `branch → PR → merge`（見上方「Git 操作語意定義」）。

## 命名

`gitize`（動詞）：把一個 app 構想改造成 repo+agent 驅動的形式。仿照 dockerize、kubernetize 的造詞慣例。

- 查證：`gitize` 目前幾乎沒有被使用（npm/PyPI 查無此名），撞名風險低。相近但語意不同的既有工具：`gitify`、`gitfy`、`gitish`、`gitsite`（皆聚焦在操作 git 本身，如推送/自動化 git 指令），沒有一個對應「repo 當 app」這個更高層次的概念。
- 名稱本身保持簡短，語意（AI agent 驅動、通用 app 框架）由 tagline／README 承載，不塞進名字裡。

## 目前待設計 / 下一步

- [ ] `/new-app` scaffold command：生出 `applications/<name>/` 的標準骨架
- [x] 第一個實際應用（飲食追蹤）：手動實作 classify + write + commit 邏輯，不求通用（見 `applications/diet-tracker/`）
- [x] 根目錄 `CLAUDE.md`：通用邏輯 + 應用路由（判斷輸入該用哪個 `applications/<name>/PROMPT.md`，或直接用通用邏輯回應）
- [ ] 等有至少兩個應用跑過一輪之後，再回頭把重複的部分抽象回共用區（`.claude/skills`）（避免過早抽象）
- [x] git 操作（commit / push / branch / PR / Issue / label）的語意定義，以及依應用類型的初步觸發規則（見上方「Git 操作語意定義」「依應用類型的觸發規則」）
- [ ] 判斷「這筆輸入是不是既有 PR/Issue 的延續」的具體規則（目前只有原則，沒有實作方式）
- [ ] 決定「直接 push vs PR flow」的判斷邏輯要不要做成可設定項

---
來源：這份文件整理自 [wellochang/knowledge](https://github.com/wellochang/knowledge) repo 的 `sessions/2026-08-13-gitize-concept.md`。
