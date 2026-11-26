---
theme: default
background: https://images.unsplash.com/photo-1593289210821-617dbde37150?q=80&w=2070
title: Herdr Mods
author: Jonathan Tang
date: 2026.11.26
info: 用 Herdr mods 客製化 layout：從 Claude Code insights 找痛點，再讓 Claude Code 把工具做出來
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
monaco: true
---

# Sharing 2026.11.26

Jonathan

---
layout: center
---

# 今天的內容

- <Link to="part1-herdr" title="Herdr"/>
- <Link to="step-up" title="Step-up 驗證：攔下、驗證、重送"/>

---
routeAlias: part1-herdr
layout: center
---

<div class="flex flex-col items-center gap-6">
  <img src="/herdr-logo.png" alt="Herdr logo" class="w-24 h-24" />
  <h1 class="!mb-0">Herdr</h1>
  <div class="opacity-70 text-2xl" style="font-family: 'Times New Roman', serif">/ˈhɝːdɚ/</div>
</div>

<!--
音標是照 herder（放牧的人）推的，官網和 README 都沒寫怎麼唸
-->


---

# 管理 terminal 和 AI agent 的桌面 app

<div class="grid grid-cols-[1fr_2fr] gap-8 items-center">

<v-clicks>

- 一次開好幾個 AI agent
- 誰跑完了？誰在等我確認？
- Herdr 把 terminal 和 agent 整合在一起

</v-clicks>

<div v-click>
  <img src="/herdr-default.png" alt="Herdr 預設畫面" class="rounded shadow" />
  <div class="text-xs opacity-60 mt-2 text-center">左邊是 space 和 agent 列表，右邊是 terminal</div>
</div>

</div>

---

# 一眼看出每個 agent 在做什麼

<div class="grid grid-cols-[2fr_3fr] gap-8 items-center">

<v-clicks>

- 依狀態分組：需要你、完成、工作中、閒置
- agent 開的 terminal、sub-agent，都會掛在它底下

</v-clicks>

<div class="flex gap-6 justify-center items-stretch">
  <div v-click="1" class="text-center flex-1 min-w-0 flex flex-col">
    <img src="/herdr-agents.png" alt="Herdr 的 agent 列表，依狀態分組" class="w-full h-auto rounded-xl shadow" />
    <div class="text-xs opacity-60 mt-auto pt-2">依狀態分組</div>
  </div>
  <div v-click="2" class="text-center flex-1 min-w-0 flex flex-col">
    <img src="/herdr-subagents.png" alt="agent 開的 terminal、sub-agent 掛在它底下" class="w-full h-auto rounded-xl shadow" />
    <div class="text-xs opacity-60 mt-auto pt-2">terminal、sub-agent 掛在開它的 agent 底下</div>
  </div>
</div>

</div>

---

# 其他特點

<div class="grid grid-cols-[3fr_2fr] gap-8 items-center">

<v-clicks>

- 用 space、分頁、分割視窗整理工作，一個 space 對應一個專案或 worktree
- 關掉視窗或更新 app，terminal 和 agent 也會繼續跑
- 可以連到其他機器，在同一個視窗管理遠端的 terminal
- 有 iOS、Android App，出門也能看 agent 在等誰

</v-clicks>

<div v-click="4" class="flex gap-4 justify-center">
  <img src="/herdr-mobile-inbox.webp" alt="Herdr 手機版 Inbox" class="h-80 rounded-xl shadow" />
  <img src="/herdr-mobile-terminal.webp" alt="Herdr 手機版 terminal" class="h-80 rounded-xl shadow" />
</div>

</div>

---

# 類似的工具

| 工具 | 特色 |
| --- | --- |
| <span class="tool"><img src="/logos/tmux-icon.svg" alt="" class="tool-logo" />tmux</span> | 老牌的分割視窗工具，不知道 agent 的狀態 |
| <span class="tool"><img src="/logos/claude-squad.png" alt="" class="tool-logo" />Claude Squad</span> | 架在 tmux 上，每個 agent 一個 git worktree |
| <span class="tool"><img src="/logos/cmux.png" alt="" class="tool-logo" />cmux</span> | 以 Ghostty 為基礎，直向分頁，每個 agent 各自通知 |
| <span class="tool"><img src="/logos/conductor.png" alt="" class="tool-logo" />Conductor</span> | 自動開 git worktree 平行跑 agent，內建 code review |
| <span class="tool"><img src="/logos/orca.png" alt="" class="tool-logo" />Orca</span> | 支援多種 CLI agent，每個 agent 一個 git worktree |

<style>
.tool {
  display: inline-flex;
  align-items: center;
  gap: 0.4em;
}
.tool-logo {
  height: 1.4em;
  width: 1.4em;
  border-radius: 0.3em;
}
table {
  font-size: 0.9em;
}
td:nth-child(1) {
  white-space: nowrap;
}
</style>

<!--
資料來源：runpane.com、traycer.ai、ailandscape.org 的比較文章（部分是廠商自己寫的），上台前再確認一次
logo 來源：tmux、cmux、Orca 取自各自 GitHub repo；Conductor 取自 conductor.build；Claude Squad 取自官網 favicon（跟 smtg-ai 的 GitHub 頭像同一張）
TODO：口頭帶出 Herdr 的差別，接到下一段 layout 客製化
-->

---
routeAlias: part2-layout
layout: center
---

# layout、mod

---

# 都是 Herdr，但可以長得完全不一樣

<div class="grid grid-cols-3 gap-4 mt-4">
  <div class="text-center">
    <img src="/layout-code.webp" alt="Code" class="rounded shadow" />
    <div class="text-sm mt-1">Code</div>
  </div>
  <div class="text-center">
    <img src="/layout-call.webp" alt="Call" class="rounded shadow" />
    <div class="text-sm mt-1">Call</div>
  </div>
  <div class="text-center">
    <img src="/layout-pasture.webp" alt="Pasture" class="rounded shadow" />
    <div class="text-sm mt-1">Pasture</div>
  </div>
  <div class="text-center">
    <img src="/layout-lcars.webp" alt="LCARS" class="rounded shadow" />
    <div class="text-sm mt-1">LCARS</div>
  </div>
  <div class="text-center">
    <img src="/layout-departures.webp" alt="Departures" class="rounded shadow" />
    <div class="text-sm mt-1">Departures</div>
  </div>
  <div class="text-center">
    <img src="/layout-agent-board.webp" alt="Agent Board" class="rounded shadow" />
    <div class="text-sm mt-1">Agent Board</div>
  </div>
</div>

<div class="text-xs opacity-60 mt-4 text-right">圖片來源：<a href="https://herdr.dev/gallery/" target="_blank">herdr.dev/gallery</a></div>

---

# 畫面與功能都可以客製化

<v-clicks>


- layout：整個畫面的版面配置，是一個 JSON 檔
  -  介面可以自由發揮排版與配色，不用等官方更新主題
- mod：放進版面裡的一個區塊，例如側邊欄、狀態列按鈕、彈出選單
  - 內建的側邊欄、分頁列、選單也是 mod，跟自己寫的 mod 地位一樣

</v-clicks>

---

# Herdr 開放了什麼

<v-clicks>

| 開放的東西 | 說明 |
| --- | --- |
| 整個介面都是檔案 | layout、快捷鍵、設定、mod 都在 `~/.config/herdr-app/`，存檔後畫面立刻更新 |
| 寫給 agent 的說明書 | 每次啟動重新產生 `AGENTS.md`，教 agent 怎麼改這個 app |
| 型別定義就是規格 | `herdr.d.ts`、`gpui-kit.d.ts`，讀了就知道有哪些 API 可用 |
| mod 能做的事 | 讀取 agent 狀態、執行外部程式、發通知、開彈出視窗、mod 之間共用狀態 |
| 安全機制 | `herdr-app check` 驗證 mod；改壞了保留上一個可用版本；固定快捷鍵一鍵還原 |

</v-clicks>

<div v-click class="mt-6">

跟 Claude Code 說「我想要一個 XX 介面」，它讀完說明書就能自己實作、自己驗證

</div>

---
routeAlias: part4-mods
layout: center
---

# 從 insights 開始

---

# Claude Code insights

<div class="grid grid-cols-[1fr_1fr] gap-8 items-center">

<v-clicks>

- 在 Claude Code 裡輸入 `/insights`
- 分析過去一個月的對話紀錄，產出一份 HTML 報告，存在 `~/.claude/usage-data/`
- 報告內容：你在做什麼、你怎麼用 Claude Code、做得好的地方、卡關之處、值得一試的功能
- 卡關之處那一段，可以接著請 Claude 發想 mod 的點子

</v-clicks>

<div v-click="4" class="text-center">
  <img src="/insights-friction.png" alt="insights 報告的 Where Things Go Wrong 段落" class="max-h-96 mx-auto rounded shadow" />
</div>

</div>

<!--
時間軸：11/11 跑 insights → 11/12～11/17 做了 10 個 mod
-->

---

# 卡關之處 → mod

| insights 發現 | mod | 做什麼 |
| --- | --- | --- |
| 選錯 base branch | Branch Guard | 狀態列顯示目前 branch 從哪條主線分出來，不符團隊慣例就標色提醒 |
| 合併順序出乎意料 | Merge Tracker | 列出我的 commit 進了哪些 branch；合併前先模擬會不會衝突、會一起帶進哪些 commit |
| base branch、合併路徑做到一半才決定 | Prompt Snippets | 常用的 prompt 範本，自動帶入票號、branch、最新的 release，一開始就講清楚 |
| 改了沒被要求的檔案 | Outline | 每則訊息底下列出 Claude 那一輪改了哪些檔案、增刪幾行 |
| 站會漏列已完成項目 | Daily Log | 提醒今天和前幾個工作日的日誌寫了沒，一鍵跑 /worklog、/standup |
| 相信過時資料 | Loose Ends | 掃過所有 repo，列出沒 commit、沒 push、做到一半的 merge／rebase |
| 同時開多個 Claude 對話 | Claude Clock | 每個 Claude 對話從幾點開始、最後一次互動、花了多少時間 |

<style>
table { font-size: 0.8em; }
td:nth-child(1), td:nth-child(2) { white-space: nowrap; }
</style>

---

# 裝別人做的 mod

<v-clicks>

- 在 <a href="https://herdr.dev/gallery/" target="_blank">herdr.dev/gallery</a> 挑一個 mod，按 Copy 複製一行字，貼給 agent

```text
Read ~/.config/herdr-app/AGENTS.md, then add this mod: herdr.dev/mods/<owner>/<name>
```

- agent 照 AGENTS.md 寫好的步驟安裝
  1. 先讀完 `RECIPE.md` 和所有檔案；有連網、執行外部程式、讀自己資料夾以外的檔案，會先告訴你
  2. 把 mod 資料夾複製到 `mods/`，名稱撞到就改名，不會覆蓋
  3. 有附 `keys.json` 就合併進你的快捷鍵，要蓋掉你在用的鍵會先問
  4. 跑 `herdr-app check` 驗證；這個版本跑不動，就照 `RECIPE.md` 重做一份

</v-clicks>

---

# 組成自己的 layout

<div class="grid grid-cols-[3fr_2fr] gap-8 items-center">

<div class="relative">
  <img src="/herdr-my-main.png" alt="我的 my-main layout" class="rounded shadow" />
  <div v-click="[1, 2]" class="hl" style="left: 62.4%; top: 0.2%; width: 37.2%; height: 4%"></div>
  <div v-click="[1, 2]" class="hl" style="left: 70.2%; top: 4.6%; width: 29.4%; height: 91.8%"></div>
  <div v-click="[2, 3]" class="hl" style="left: 45.2%; top: 96.8%; width: 54.4%; height: 3.2%"></div>
  <div v-click="3" class="hl" style="left: 0.2%; top: 0.2%; width: 18.6%; height: 99.6%"></div>
</div>

<v-clicks>

- 右上分頁：切換右側欄
  - Files、Changes、Port Manager
  - Merge Tracker、Outline、Loose Ends
  - 圖中打開的是 Merge Tracker
- 下方狀態列
  - Branch Guard
  - Prompt Snippets
  - Claude Clock
  - Daily Log
- 左邊：space 和 agent 列表維持預設

</v-clicks>

</div>

<style>
.hl {
  position: absolute;
  border: 3px solid #ef4444;
  border-radius: 6px;
  pointer-events: none;
}
</style>

<!--
截圖只模糊了第一行的本機檔案路徑和信裡的驗證碼，其餘照原樣
狀態列由左到右：branch（Branch Guard，顯示從 develop 分出、領先 1）→ Prompts（Prompt Snippets）→ 6m 11/19…（Claude Clock）→ Worklog／Standup（Daily Log）
-->

---
layout: center
---

# DEMO

---
routeAlias: step-up
layout: center
---

# Step-up 驗證

<div class="opacity-70 mt-2">攔下、驗證、重送</div>

<div class="absolute bottom-10 right-14 text-xl opacity-80">→ Claude Artifact</div>

---
layout: center
class: text-center
---

<div class="flex flex-col items-center justify-center h-full">
  <h1>The end</h1>
  <PoweredBySlidev />
</div>

---
layout: center
class: text-center
---

# 11/28（六）記得回家投票 🗳️
