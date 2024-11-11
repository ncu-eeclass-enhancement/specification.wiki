# 基本架構

<img src="https://github.com/user-attachments/assets/f58751a8-3cfb-4fdb-8049-34de286b732e" width=600 />

# 登入

- 使用者使用 extension 時，eeclass 可能為未登入或已登入的狀態，extension 在每次切換 eeclass 頁面時都需要檢查登入狀態。
  - 未登入：所有功能不啟用。
  - 已登入：在每次向後端的 request，都要在 headers 中帶入

    ```json
    { "X-With-Cookie": "PHPSESSID=...; account=...; accesstoken=..." }
    ```

# 課程內容重點整理

## 前端與概覽

[Figma](https://www.figma.com/design/eut9i8cXKOBFcKRCG18FuD/EEClass-With-AI?node-id=1-9&t=gANPPYOIFWQWut3o-1)

- 在左側新增一個 entry point，點擊後在右下角彈出聊天視窗

  |Entry Point|Chat Room|
  |-|-|
  |![image](https://github.com/user-attachments/assets/ed5ff966-971c-4a6a-ac4c-2eb2559de187)|![image](https://github.com/user-attachments/assets/616b40e9-8fb0-4811-97d6-999a7cf0585d)|

  - 在 overlay 外點擊將關閉聊天室，保留對話紀錄
  - 訊息輸入框最多三行，超過需使用 scroller

- 開啟聊天室的同時，需爬取課程教材（僅限 PDF 檔）

  - extension 送請求到 backend，取得回覆前，輸入框 disabled、播放 loading 圓圈動畫
  - 透過 web crawler 下載課程教材，並透過 rag 建立索引
  - 需要 cache 機制，若教材沒有更新，不需要重新下載及 index

- 輸入聊天室訊息後，以 streaming 的方式將文字訊息逐步顯示在聊天室中。

- 在訊息回覆完畢以前，disable 輸入框。

- 無編輯、中斷功能。

## Web Crawler

- 取得課程教材最後更新時間

  ```python
  def last_update(cookie: str, course_id: str) -> datetime
  ```

- 取得課程教材的檔案

  ```python
  class Handouts:
      filename: str
      content: bytes
      updated_time: datetime
  
  def get_handouts(cookie: str, course_id: str) -> list[Handouts]
  ```

## LLM

待確認

## API Gateway

- 請求建立教材索引

  ```raml
  /message/{courseId}/index:
    post:
      headers:
        X-With-Cookie:
          example: PHPSESSID=...; account=...; accesstoken=...
      responses:
        200:
          application/json:
            type: object
            properties:
              history:
                type: array
                items:
                  type: object
                  properties:
                    sender:
                      type: number
                      description: 0->system, 1->user
                    content:
                      type: string
  ```

- 傳送訊息

  ```raml
  /message/{courseId}/send:
    post:
      headers:
        X-With-Cookie:
          example: PHPSESSID=...; account=...; accesstoken=...
      body:
        application/json:
          type: object
          properties:
            content:
              type: string
      responses:
        200:
          application/json:
            type: object
            properties:
              sender:
                type: number
                description: 0->system, 1->user
              content:
                type: string
  ```

# 課程通知
