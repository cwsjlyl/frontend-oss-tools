# 前端與設計開源工具

本目錄整理 [Lawrence Teh《AI 前端開發常用的 17 個 GitHub 開源工具》](https://madebyteh.com/zh-hant/notes/ai-frontend-open-source-tools/) 介紹的 17 個免費開源項目，以及本帳戶已 fork 的兩個設計工具（合共 19 項）。全部為免費開源；沒有免費方案的不要用。

官方倉請用下面的上游連結。本目錄只做說明與分類，**不要再 fork 該 17 個大型官方倉**。

## 使用原則

- 先判斷現有技術栈，只挑真正解到該問題、並且可獨立接入的部份。
- 不要強行把現有教育遊戲改成 React、shadcn/ui 或 Tailwind。既有純前端（HTML/CSS/JS/TS + Vite）、Phaser、PixiJS、Three.js 或 Babylon.js 項目，只在相容時才加入（例如 Lucide 圖示、Motion 動畫、Playwright 測試）。
- `shadcn/ui`、Radix、Magic UI、Sonner、dnd kit、Recharts 以 React 為主；只在新的 React／網頁項目、並且現有依賴相容時才採用。
- 接入前先讀該倉 GitHub 的 `README`（設計 Skill 則讀 `SKILL.md`）。只裝需要的部份，不要一次把整套加進現有遊戲。
- 改完介面後，用 Playwright 在電腦、手機和 iPad（直向及橫向）測試排版與觸控。

## 美感與設計規範

設計類 Skill 可用於任何前端頁面的美感與動畫規範，不限架構。

1. [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — 按行業和產品風格生成配色、字體和介面規範。
2. [Taste Skill](https://github.com/Leonxlnx/taste-skill) — 約束排版、字體與配圖，減少模板感。
3. [Impeccable](https://github.com/pbakaus/impeccable) — 用介面品質規則檢查和精修現有頁面。
4. [Emil Kowalski Skills](https://github.com/emilkowalski/skills) — 微互動曲線和動畫時長。

## 原型、樣式與基礎元件

5. [Penpot](https://github.com/penpot/penpot) — 開源免費原型工具，可匯出前端程式碼和設計變數。
6. [shadcn/ui](https://github.com/shadcn-ui/ui) — 把元件原始碼複製進專案再改；限 React。
7. [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) — 用 class 控制版面、間距和響應式；只在新項目或已用 Tailwind 的專案使用。
8. [Radix UI](https://github.com/radix-ui/primitives) — 無樣式互動元件（對話框、下拉選單、鍵盤操作）；限 React。
9. [Lucide](https://github.com/lucide-icons/lucide) — 開源線條圖示，風格統一。

## 微互動、動畫與常用元件

10. [Motion](https://github.com/motiondivision/motion) — Web 動畫（彈簧、版面過渡、捲動動畫）。
11. [Magic UI](https://github.com/magicuidesign/magicui) — 帶光效和動畫的現成元件；限 React。
12. [Floating UI](https://github.com/floating-ui/floating-ui) — 懸浮選單、提示和下拉選單定位，避免溢出畫面。
13. [Sonner](https://github.com/emilkowalski/sonner) — 輕量提示通知；主要 React。
14. [dnd kit](https://github.com/clauderic/dnd-kit) — 看板或列表拖曳重排；限 React。
15. [Recharts](https://github.com/recharts/recharts) — 互動圖表；限 React。

## 預覽與瀏覽器驗收

16. [Storybook](https://github.com/storybookjs/storybook) — 把元件單獨抽出來預覽各種狀態；只在已有元件庫或明確需要時才加。
17. [Playwright](https://github.com/microsoft/playwright) — 用真實瀏覽器跑頁面並截圖驗收排版和互動。優先用專案內已有的 Playwright 設置。

## 本帳戶已 fork 的設計工具

這兩項不在原文 17 個之內，係帳戶內已有的 fork，供像素／偽 3D 設計使用。不要把這兩個工具倉複製進教育遊戲項目；只在需要相關效果時，於獨立工作目錄取用。

- [sprite-stacking](https://github.com/cwsjlyl/sprite-stacking)（上游 [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)）— 把四視圖像素圖做成可旋轉的偽 3D sprite。
- [shapeshift-labs-ink-studio](https://github.com/cwsjlyl/shapeshift-labs-ink-studio)（上游 [siliconjungle/shapeshift-labs-ink-studio](https://github.com/siliconjungle/shapeshift-labs-ink-studio)）— 像素風 Gaussian splat 雕塑、動畫與模擬。

## 來源

說明整理自 [Lawrence Teh 原文](https://madebyteh.com/zh-hant/notes/ai-frontend-open-source-tools/)，並加上本專案嘅使用原則。各工具以官方 GitHub 倉為準。
