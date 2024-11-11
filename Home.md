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

# 開發流程與規範

## GitHub Tour

我們使用 GitHub 作為 remote repository 外，同時將其作為專案管理、進度追蹤以及規格書撰寫的工具。

### Repositories

- [chrome-extension](https://github.com/ncu-eeclass-enhancement/chrome-extension): 僅存放 Chrome extension 的程式碼，以 TypeScript 撰寫。
- [backend](https://github.com/ncu-eeclass-enhancement/backend): 存放所有後端功能，以 Python 實作。
  
  > 各項功能放在各自的資料夾中，由 API 呼叫其他模組。

### Projects

[AI Assistant Extension](https://github.com/orgs/ncu-eeclass-enhancement/projects/1) 為本次課程需完成的專案。

- 我們採用 Kanban Board 的方式進行，上面每個任務我們稱之為 ticket
- 狀態說明：
  - Backlog：
    - (Drafted): 尚未完成規劃的 features 與 bugs。
    - (Issued): 已完成規劃的 features 與 bugs。應附上 spec 的連結。
  - Ready：dev 與 planner 或 bug reporter 已確認規格完整，可以開始開發。
  - In Progress：正在開發的 features 或 bugs。
  - Done：相關 pull requets 已 merge 進 main。
- Feature ticket 通常是比較大的、粗略的，實作時可自行拆分成數個 sub tasks，名稱為 `[LABEL](ORIGINAL_NUM) TITLE`，並在 issue description 附上 sub tasks 的 issue 連結
  
  > 範例：
  > 
  > ![image](https://github.com/user-attachments/assets/abc90755-b12b-4a32-addb-00a87f43def8)
  >
  > 若我想拆分成 *資料庫建表* 以及 *API 實作*，名稱則分別可以為 `[API](1) History db table`, `[API](1) Indexing endpoint`

## Commit Convention

- **Branch On Ticket**
  
  請在不同的 branch 開發，以確保開發歷程可回溯、並避免衝突。其中 branch name 為該 ticket 的編號與內容概述，空格以 `_` 連接。
  
  > 範例：
  >
  > ![image](https://github.com/user-attachments/assets/ea512b2a-1980-4beb-a81c-23da7d3a8587)
  >
  > 這張 ticket 對應到的 branch name 為 `1_write_development_flow`

  > - 開啟新 branch 指令: `git checkout -b BRANCH_NAME`
  > - 將新 brach 推送至 remote: `git push -u origin BRANCH_NAME`
  > - 進入特定 branch 指令: `git checkout BRANCH_NAME`

- **Pull Request**
  
  由於大家都很忙碌，為了加速開發，我們不需進行 code review，但仍要發佈 pull request 才能 merge 進 main。PR 名稱與 branch name 相同。並且請使用 squash merge 的方式，以避免產生過多無謂的 commit 紀錄，如下圖被選中的的藍色選項。

  ![image](https://github.com/user-attachments/assets/a39aed1a-bf8e-4266-89f7-9992f49b8cb7)

