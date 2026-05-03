# classroom-tools — AGENTS.md

## 專案入口

專案名稱：classroom-tools
專案用途：放班級互動工具與教學應用
主要工作目錄：G:\我的雲端硬碟\classroom-tools
GitHub repo：https://github.com/cfnianwixtar-del/classroom-tools
預設 branch：main

## Obsidian 對應筆記

Obsidian vault：G:\我的雲端硬碟\2ndbrain
專案駕駛艙：classroom-tools/專案工作流程.md
收工時優先更新：同上

> 注意：專案駕駛艙是 Obsidian vault 裡的一篇筆記，不是工作資料夾裡的 Markdown 檔。

## 工作桌 + 三個家

- 工作桌：G:\我的雲端硬碟\classroom-tools
- GitHub：https://github.com/cfnianwixtar-del/classroom-tools
- Obsidian：G:\我的雲端硬碟\2ndbrain + classroom-tools/專案工作流程.md
- Firebase：wixtar-564e9

## 同步規則

開工時：
- 使用 `startup-sync` 流程
- 讀本檔
- 讀 Obsidian 駕駛艙
- 檢查 Git 狀態
- 不自動 pull / commit / push

收工時：
- 使用 `shutdown-sync` 流程
- 更新 Obsidian 駕駛艙
- 如規則、路徑、專案邊界改變才更新本檔
- 需要時 commit + push GitHub

新專案初始化時：
- 使用 `project-init-sync` 流程

## 主要檔案

入口檔：待建立
設定檔：AGENTS.md、.gitignore、firebase.json（需要 Firebase 部署時再加入）
部署位置：GitHub Pages

## 不要做

- 不要把每日進度寫進 AGENTS.md
- 不要自動納入無關 git 變更
- 不要把 API key、token、密碼寫進 repo
- 不要儲存學生姓名；正式資料只用座號與班級代號
