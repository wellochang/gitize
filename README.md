# gitize

Turn an app idea into a git repo an AI agent can run: the repo is the data model and logic, git operations are the write interface, and a chat client (e.g. Claude app) is the input surface.

用 git repo 定義 app 的資料與邏輯，讓 AI agent 讀取、判斷、寫入。

See [`docs/concept.md`](docs/concept.md) for the full concept and open design questions, and [`CLAUDE.md`](CLAUDE.md) for how the agent routes a given input between the general logic and a specific app under `applications/`.
