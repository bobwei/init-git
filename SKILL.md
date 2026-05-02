---
name: init-git
description: 在當前專案目錄初始化 Git repository，並可選擇性地透過 GitHub CLI（gh）在 GitHub 建立 private repository。當使用者說「初始化 git」、「幫這個專案開 git」、「git init」、「建立 git repo」、「弄一個 private repo」、「幫我加上版本控制系統」、「幫我初始化版本控制系統」之類的需求時使用。
---

# init-git

在當前專案目錄初始化 Git，並選擇性地建立 GitHub private repository。

## 步驟

1. 確認執行目錄：
   - 預設使用「目前工作目錄」。
   - 開始之前，先告知使用者要在哪個目錄執行（用絕對路徑），再往下進行。

2. 檢查當前目錄是否已是 Git repository：
   ```sh
   git rev-parse --is-inside-work-tree 2>/dev/null
   ```
   - exit code `0`：已是 git repo。告知使用者並詢問是否仍要繼續做 GitHub 相關步驟（步驟 5、6）；若不要就停止。
   - 非 0：繼續下一步。

3. 執行初始化：
   ```sh
   git init
   ```

4. 詢問使用者是否要建立初次 commit：
   - 若否：跳過。
   - 若是：
     - 先提醒使用者檢查（或建立）`.gitignore`，避免把不該入版控的檔案 commit 進去。
     - 執行：
       ```sh
       git add -A && git commit -m "Initial commit"
       ```
   - 注意：若後面要把 repo push 到 GitHub（步驟 6），必須至少有一個 commit。

以下步驟全為**選擇性**。如果使用者不需要連到 GitHub，到步驟 4 就結束。

5. 檢查 GitHub CLI（gh）是否安裝與登入狀態：
   - 用 `command -v gh` 確認是否安裝。
   - 若**未安裝**：
     - 引導使用者用 `brew install gh` 安裝（macOS / Homebrew）。
     - 其他平台請參考 https://cli.github.com/ 。
     - 安裝完成後請使用者執行 `gh auth login` 登入。
     - 等使用者回報完成後再繼續。
   - 若**已安裝**：執行 `gh auth status` 確認是否已登入。
     - 未登入：引導使用者執行 `gh auth login`，等完成後再繼續。

6. 詢問使用者是否要在 GitHub 建立 private repository：
   - 若否：流程結束。
   - 若是：
     - 詢問 repo 名稱（預設可用當前目錄名稱，但要先跟使用者確認）。
     - 確認本機已有至少一個 commit；若步驟 4 跳過了，先回到步驟 4 完成。
     - 確認當前目錄沒有名為 `origin` 的 remote（用 `git remote get-url origin` 檢查）。如果已存在，先告知使用者，不要直接覆蓋。
     - 執行：
       ```sh
       gh repo create <repo-name> --private --source=. --remote=origin --push
       ```

7. 回報最終狀態：
   - 本機 git repo 的絕對路徑。
   - 是否已建立 GitHub remote、是否為 private、以及 repo URL（若有建立）。

## 備註

- 步驟 4–6 都是選擇性的，由使用者決定；預設只執行步驟 1–3 的本機 git init。
- 不要擅自幫使用者建立 `.gitignore`、`README.md`、`LICENSE` 等檔案，除非使用者明確要求。
- `gh repo create --source=. --push` 需要至少一個 commit，否則不會 push 任何內容。
- 不要在沒有確認的情況下覆蓋已存在的 `origin` remote。
