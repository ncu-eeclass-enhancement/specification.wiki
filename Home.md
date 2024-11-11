# 關於

這份 Wiki 描述了工作分配、開發流程與規範、功能規格書 (Spec)。若有任何寫得不清楚的地方、問題，隨時發 [Issue](https://github.com/ncu-eeclass-enhancement/specification/issues) 並 Assign 給負責人。

# 工作分配

|GitHub Account|Responsibilities|
|-|-|
|[@an920107](https://github.com/an920107)|PM, Planner, API Gateway, Database|
|[@boyiliu1007](https://github.com/boyiliu1007)|Chrome Extension|
|[@takoooo1201](https://github.com/takoooo1201)|LLM|
|[@yuan3x2](https://github.com/yuan3x2)|Web Crawler|
|[@Zoe-Cookie](https://github.com/Zoe-Cookie)|Notification|

> Designer 目前從缺

# 開發流程

## GitHub Tour

我們使用 GitHub 作為 remote repository 外，同時將其作為專案管理、進度追蹤以及規格書撰寫的工具。

### Repositories

- [chrome-extension](https://github.com/ncu-eeclass-enhancement/chrome-extension): 僅存放 Chrome extension 的程式碼，以 TypeScript 撰寫。
- [backend](https://github.com/ncu-eeclass-enhancement/backend): 存放所有後端功能，以 Python 實作。

### Projects

[AI Assistant Extension](https://github.com/orgs/ncu-eeclass-enhancement/projects/1) 為本次課程需完成的專案。

- 我們採用 Kanban Board 的方式進行
- 狀態說明：
  - Backlog：
    - (Drafted): 尚未完成規劃的 features 與 bugs。
    - (Issued): 已完成規劃的 features 與 bugs。應附上 spec 或 bug issue 的連結。
  - Ready：dev 與 planner 或 bug reporter 已確認規格完整，可以開始開發。
  - In Progress：正在開發的 features 或 bugs。
  - Done：相關 pull requets 已 merge 進 main。


