# 基本架構

![image](https://github.com/user-attachments/assets/b484fa1e-087d-42a2-9199-8b70d55cf1dd)

# 登入

- 使用者使用 extension 時，eeclass 可能為未登入或已登入的狀態，extension 在每次切換 eeclass 頁面時都需要檢查登入狀態。
  - 未登入：所有功能不啟用。
  - 已登入：在每次向後端的 request，都要在 headers 中帶入

    ```json
    { "With-Cookie": "PHPSESSID=...; account=...; accesstoken=..." }
    ```

# 課程內容重點整理

# 課程通知
