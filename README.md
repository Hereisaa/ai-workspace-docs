# ai-workspace-docs

AI 工作區的可瀏覽文件集合，以 GitHub Pages 發佈：
**<https://hereisaa.github.io/ai-workspace-docs/>**

## 目前收錄

- **[index.html](./index.html)** — 文件集首頁（目錄頁）
- **[agents-catalog.html](./agents-catalog.html)** — Claude Code / Gemini CLI 共用的 sub-agents 總覽（190 支，核心 6 + agency-agents 184），支援搜尋、部門分頁、指令一鍵複製

## 新增文件流程

1. 把新 HTML 丟進 repo（根目錄或子資料夾皆可）
2. 在 `index.html` 的 `<div class="docs">` 內複製一張 `doc-card` 區塊，改 `href` / `tag` / `h3` / `p`
3. `git add . && git commit -m "add xxx doc" && git push`
4. 約 1 分鐘後 Pages 自動重新部署

## 相關來源

- Agents 定義：`ai-workspace/.ai/agents/`（核心 6 支）
- Agency 擴充：[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)（184 支）

## 相關來源

- Agents 定義：`ai-workspace/.ai/agents/`（核心 6 支）
- Agency 擴充：[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)（184 支）
