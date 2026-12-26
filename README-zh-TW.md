# Awesome Frontend Agent Skills

[English](./README.md) | 繁體中文

> 收錄**含有 `SKILL.md` 檔案**的前端相關 Agent Skills 儲存庫。大部分可透過 `npx skills add` 安裝。
>
> 不收錄： llms.txt、.cursorrules、AGENTS.md、CLAUDE.md 等其他格式。

想推薦技能？請先閱讀[貢獻指南](./CONTRIBUTING.md#貢獻指南)。

## 目錄

- [安裝工具](#安裝工具)
- [框架 Frameworks](#框架-frameworks)
- [UI 元件庫 Component Libraries](#ui-元件庫-component-libraries)
- [設計 Design](#設計-design)
- [動畫 Animation](#動畫-animation)
- [測試 Testing](#測試-testing)
- [程式碼品質 Code Quality](#程式碼品質-code-quality)
- [TypeScript](#typescript)
- [建置工具 Build Tools](#建置工具-build-tools)
- [影片製作 Video](#影片製作-video)
- [認證 Auth](#認證-auth)
- [ORM / 資料庫](#orm--資料庫)
- [Mobile / React Native](#mobile--react-native)
- [技能管理工具](#技能管理工具)

---

## 安裝工具

所有技能皆可透過 [Vercel Skills CLI](https://github.com/vercel-labs/skills) 安裝：

```
# 安裝特定技能
npx skills add <owner/repo> --skill <skill-name>

# 列出儲存庫中所有技能
npx skills add <owner/repo> --list

# 安裝至特定代理
npx skills add <owner/repo> --skill <name> -a claude-code -a cursor

# 安裝至所有代理
npx skills add <owner/repo> --all

```

---

## 框架 Frameworks

### 一般前端 General Frontend

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `frontend-ui-engineering` — 元件架構、設計系統、狀態管理、響應式設計、WCAG 2.1 AA 無障礙設計；建立或修改使用者介面時自動觸發 | `npx skills add addyosmani/agent-skills --skill frontend-ui-engineering` |
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | `modern-web-guidance` — Chrome 團隊維護、可搜尋的現代 Web 平台最佳實踐，涵蓋 HTML/CSS/前端 JS（dialog/popover、anchor positioning、container queries、view transitions、表單、Core Web Vitals、無障礙）；避免 AI 寫出過時的寫法 | `npx skills add GoogleChrome/modern-web-guidance --skill modern-web-guidance` |
| [vojtaholik/good-css](https://github.com/vojtaholik/good-css) | `good-css` — 用現代 CSS 技巧取代層層斷點、多餘的包裝元素與 script：版面、間距、文字與媒體、互動狀態、動態、dialog/popover、捲動；適用純 CSS、Tailwind、StyleX、CSS-in-JS，並附瀏覽器支援說明 | `npx skills add vojtaholik/good-css --skill good-css` |

### React

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) 🔺 官方 | `vercel-react-best-practices` — 62 條規則、8 大類（消除 waterfall、bundle 最佳化、Server Side 效能、re-render 最佳化等） | `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-composition-patterns` — 可擴充的 React 組合模式：用 compound components、render props、context provider 取代越長越多的 boolean props；可重用的元件 API；React 19 API 變更 | `npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns` |
| [millionco/react-doctor](https://github.com/millionco/react-doctor) | `react-doctor` — 掃描 React codebase 的安全性、效能、正確性與架構問題，輸出 0-100 分診斷報告（`npx react-doctor@latest . --verbose --diff`） | `npx skills add millionco/react-doctor --skill react-doctor` |
| [wshobson/agents](https://github.com/wshobson/agents) | `react-state-management` — React 狀態管理完整指南：Zustand、Redux Toolkit、Jotai、React Query、URL State 選型決策與模式 | `npx skills add wshobson/agents --skill react-state-management` |
| [softaworks/agent-toolkit](https://github.com/softaworks/agent-toolkit) | `react-dev` — React 19 TypeScript 型別安全指南（元件模式、事件處理、hooks 型別、泛型元件、Server Components、TanStack Router 整合） | `npx skills add softaworks/agent-toolkit --skill react-dev` |

## Angular

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [angular/skills](https://github.com/angular/skills) 🔺 官方 | `angular-developer` — Angular 程式碼產生與架構指引：signals（linkedSignal、resource、httpResource）、表單、DI、路由、SSR/hydration、無障礙、樣式、測試、CLI 工具 | `npx skills add angular/skills --skill angular-developer` |
|  | `angular-new-app` — 以 Angular CLI 建立採用現代預設值的新專案 | `npx skills add angular/skills --skill angular-new-app` |

> 📌 由 Angular 官方團隊維護；提供建議前會先確認專案的 Angular 版本。

### Vue 🆕

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-best-practices` — Vue 開發最佳實踐 | `npx skills add vuejs-ai/skills --skill vue-best-practices` |
| [antfu/skills](https://github.com/antfu/skills) | `vue` — Vue 開發技能（Anthony Fu 維護） | `npx skills add antfu/skills --skill vue` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-debug-guides` — Vue 除錯指南 | `npx skills add vuejs-ai/skills --skill vue-debug-guides` |
| [vueuse/skills](https://github.com/vueuse/skills) 🔺 官方 | `vueuse-functions` — VueUse 組合式函數最佳實踐 | `npx skills add vueuse/skills --skill vueuse-functions` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-pinia-best-practices` — Pinia 狀態管理最佳實踐 | `npx skills add vuejs-ai/skills --skill vue-pinia-best-practices` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `create-adaptable-composable` — 可複用 composable 設計模式 | `npx skills add vuejs-ai/skills --skill create-adaptable-composable` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-router-best-practices` — Vue Router 4 模式：導覽守衛（navigation guards）、路由參數、路由與元件生命週期的互動 | `npx skills add vuejs-ai/skills --skill vue-router-best-practices` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-testing-best-practices` — 以 Vitest 與 Vue Test Utils 測試 Vue：元件測試、mock、測試模式，E2E 則用 Playwright | `npx skills add vuejs-ai/skills --skill vue-testing-best-practices` |

> 📌 Vue.js 官方仍未提供 SKILL.md，但社群已有高品質技能可用。

### Next.js

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [vercel/next.js](https://github.com/vercel/next.js/tree/canary/skills) 🔺 官方 | `next-performance`、`next-cache-components-adoption`、`next-cache-components-optimizer`、`next-partial-prefetching-adoption`、`next-partial-prefetching-optimizer`、`next-bundle-optimizer`、`next-dev-loop` — 隨 Next.js 原始碼發佈的工作流程技能：診斷慢速路由、導入 Cache Components 與 Partial Prefetching、縮減 client bundle、在執行中的 App 驗證修改 | `npx skills add vercel/next.js` |
| [wshobson/agents](https://github.com/wshobson/agents) | `nextjs-app-router-patterns` — App Router 完整模式：Server Components、Server Actions、Parallel Routes、Streaming、Route Handlers | `npx skills add wshobson/agents --skill nextjs-app-router-patterns` |

### Nuxt 🆕

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [antfu/skills](https://github.com/antfu/skills) | `nuxt` — Nuxt 開發最佳實踐（Anthony Fu 維護） | `npx skills add antfu/skills --skill nuxt` |
| [nuxt/ui](https://github.com/nuxt/ui) 🔺 官方 | `nuxt-ui` — Nuxt UI 元件開發 | `npx skills add nuxt/ui --skill nuxt-ui` |
| [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) | `nuxt` — Nuxt 框架完整開發技能 | `npx skills add onmax/nuxt-skills --skill nuxt` |
| [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) | `reka-ui` — Reka UI 元件庫（Vue 無頭元件） | `npx skills add onmax/nuxt-skills --skill reka-ui` |
| [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) | `nuxt-ui` — Nuxt UI 整合 | `npx skills add onmax/nuxt-skills --skill nuxt-ui` |

### Svelte / SvelteKit

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [sveltejs/ai-tools](https://github.com/sveltejs/ai-tools) 🔺 官方 | `svelte-code-writer` — Svelte 程式碼生成（官方團隊維護） | `npx skills add sveltejs/ai-tools --skill svelte-code-writer` |
|  | `svelte-core-bestpractices` — 撰寫快速、穩健、現代 Svelte 程式碼的指引：反應性、事件處理、樣式、函式庫整合 | `npx skills add sveltejs/ai-tools --skill svelte-core-bestpractices` |

### Solid

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [solidjs/solid](https://github.com/solidjs/solid) 🔺 官方 | `solid-2.0`、`reactivity-diagnostics`、`server-components`、`agent-loops` — 給 agent 的 Solid 2.0 入門（API 與 Solid 1.x、React 都不同）、`STRICT_READ_UNTRACKED` 等開發期診斷碼的修法、`@solidjs/web` 的 server component 與 slot 規則、用 `@solidjs/diagnostics` 產出的 artifact 驗證生成的程式碼 | `npx skills add solidjs/solid --skill solid-2.0` |

> 📌 以 Solid 2.0 為準。`solid-2.0` 入門技能也隨 `solid-js` npm 套件發佈（`node_modules/solid-js/skills/solid-2.0/`）。

### TanStack

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [deckardger/tanstack-agent-skills](https://github.com/deckardger/tanstack-agent-skills) | `tanstack-start-best-practices` — TanStack Start 全端框架最佳實踐 | `npx skills add deckardger/tanstack-agent-skills --skill tanstack-start-best-practices` |
| [deckardger/tanstack-agent-skills](https://github.com/deckardger/tanstack-agent-skills) | `tanstack-query-best-practices` — TanStack Query 最佳實踐 | `npx skills add deckardger/tanstack-agent-skills --skill tanstack-query-best-practices` |

### Remix / React Router

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [remix-run/react-router](https://github.com/remix-run/react-router) 🔺 官方 | `react-router` — React Router 的 Framework、Data、Declarative 與 RSC 模式：路由、loaders、actions、表單、fetchers、pending UI、SSR/SPA/預先渲染、middleware、版本升級 | `npx skills add remix-run/react-router --skill react-router` |

---

## UI 元件庫 Component Libraries

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [shadcn/ui](https://ui.shadcn.com/docs/skills) 🔺 官方 | `shadcn` — 偵測專案設定（isRSC、Tailwind 版本、iconLibrary）、嚴格組合規則（FieldGroup、語義色彩、gap 排版、icon `data-icon`）、CLI 工作流程 | `npx shadcn@latest add skills` |
| [wshobson/agents](https://github.com/wshobson/agents) | `tailwind-design-system` — Tailwind v4 CSS-first 設計系統（`@theme` 配置、CVA 元件、Compound Components、暗黑模式、原生 CSS 動畫） | `npx skills add wshobson/agents --skill tailwind-design-system` |
| [giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit) | `shadcn-ui` — shadcn/ui 完整使用指南（Radix UI、Zod 表單驗證、圖表、受控元件） | `npx skills add giuseppe-trisciuoglio/developer-kit --skill shadcn-ui` |
| [jezweb/claude-skills](https://github.com/jezweb/claude-skills) | `tailwind-theme-builder` — Tailwind v4 + shadcn/ui 主題設定：以 `@theme inline` 設定 CSS 變數、暗黑模式切換、v3 → v4 遷移問題排除（僅支援 Claude Code） | `npx skills add jezweb/claude-skills --skill tailwind-theme-builder` |
| [vercel/components.build](https://github.com/vercel/components.build) 🔺 官方 | `building-components` — Vercel 元件建構指南 | `npx skills add vercel/components.build --skill building-components` |
| [mui/material-ui](https://github.com/mui/material-ui) 🔺 官方 | `material-ui-styling`、`material-ui-theming`、`material-ui-nextjs`、`material-ui-tailwind` — MUI 官方指引：sx、styled 與 theme overrides 的選擇、createTheme/colorSchemes/CSS 變數、Next.js App Router 整合、Tailwind v4 cascade layers | `npx skills add mui/material-ui --skill material-ui-styling` |
| [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) 🔺 官方 | `chakra-ui-builder`、`chakra-ui-migrate`、`chakra-ui-refactor` — 以 Chakra UI v3 建立元件與主題（tokens、semantic tokens、recipes）、v2 → v3 遷移、把 Tailwind/CSS Modules/styled-components 程式碼轉成 Chakra | `npx skills add chakra-ui/chakra-ui --skill chakra-ui-builder` |
| [vercel/ai-elements](https://github.com/vercel/ai-elements) 🔺 官方 | `ai-elements` — 用 AI Elements 元件（以 shadcn/ui 為基礎）打造 AI 聊天介面：對話、訊息、工具呼叫的顯示、prompt 輸入框等 | `npx skills add vercel/ai-elements --skill ai-elements` |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) 🔺 官方 | `ui-sdk` — 用 ui-sdk 的無樣式元件在 React、Vue、Svelte、Solid、Angular 或 web components 打造介面：組合元件、以 `@ui-sdk/core` 的行為補上缺少的元件、讓 agent 能操作介面（WebMCP）、測試鍵盤、焦點、ARIA、SSR 與 RTL | `npx skills add vercel-labs/ui --skill ui-sdk` |
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) 🔺 官方 | `migrate-radix-to-base` — 把 React 元件從 Radix UI 遷移到 Base UI，可逐一元件或整個專案進行，也能切換 shadcn/ui 專案的底層元件庫 | `npx skills add shadcn-ui/ui --skill migrate-radix-to-base` |
| [heroui-inc/heroui](https://github.com/heroui-inc/heroui) 🔺 官方 | `heroui-react`、`heroui-theming`、`heroui-migration`、`heroui-native` — 以 HeroUI v3（Tailwind CSS v4 + React Aria）開發：查詢元件文件、純 CSS 主題與 design tokens、v2 → v3 遷移、React Native 版的 HeroUI Native | `npx skills add heroui-inc/heroui --skill heroui-react` |
| [saadeghi/daisyui](https://github.com/saadeghi/daisyui) 🔺 官方 | `daisyui` — 搭配 Tailwind CSS 4 的 daisyUI 5 參考：各元件的 class 名稱與標記寫法、語意化色彩、主題、安裝與設定 | `npx skills add saadeghi/daisyui --skill daisyui` |
| [ant-design/ant-design-cli](https://github.com/ant-design/ant-design-cli) 🔺 官方 | `antd` — 離線查詢 Ant Design v4/v5/v6 的 props、範例、design tokens 與語意化 classNames，除錯並分析專案的 antd 用法、跨大版本遷移（會用到 `@ant-design/cli` npm 套件） | `npx skills add ant-design/ant-design-cli --skill antd` |
| [huntabyte/shadcn-svelte](https://github.com/huntabyte/shadcn-svelte) 🔺 官方 | `shadcn-svelte` — 在 Svelte 專案新增、組合、調整樣式與除錯 shadcn-svelte 元件：CLI 工作流程、import 慣例、表單與樣式規則、設計系統 preset | `npx skills add huntabyte/shadcn-svelte --skill shadcn-svelte` |
| [resend/react-email](https://github.com/resend/react-email) 🔺 官方 | `react-email` — 用 React 元件與 Tailwind 製作 HTML 電子郵件範本、預覽並輸出成 HTML、嵌入 React Email 視覺化編輯器（可選擇用 Resend 寄送，需要帳號） | `npx skills add resend/react-email --skill react-email` |

---

## 設計 Design

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max` — 含 50+ 風格、161 色彩組合、57 字型配對、99 UX 準則、25 圖表類型，支援 `--design-system`/`--domain`/`--stack` 查詢 | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `web-design-reviewer` — 網頁設計審查與回饋 | `npx skills add github/awesome-copilot --skill web-design-reviewer` |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `impeccable` — 給 coding agent 的設計詞彙：設計、改版、評論、稽核、打磨或加上動態（網站、儀表板、App UI、元件、原生畫面、DESIGN.md），內建避免 AI 罐頭 UI 的精選反模式 | `npx skills add pbakaus/impeccable --skill impeccable` |
| [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) 🔺 官方 | `figma-design-to-code`、`figma-implement-motion`、`figma-code-connect`、`figma-generate-library` — Figma 官方 MCP 技能：把 Figma 設計實作成程式碼、把 Figma 動態轉成正式動畫程式碼、用 Code Connect 對應元件、從 codebase 建立 Figma 設計系統 | `npx skills add figma/mcp-server-guide --skill figma-design-to-code` |
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design` — Anthropic 的視覺設計技能：決定美學方向、字體排印，做出不像罐頭模板的設計選擇 | `npx skills add anthropics/skills --skill frontend-design` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `web-design-guidelines` — 依 Vercel Web Interface Guidelines 審查 UI 程式碼（無障礙、UX、互動細節） | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `design-taste-frontend` — 反 AI 罐頭感的前端技能：藝術指導、真實圖像、一致的視覺系統，並以瀏覽器檢查取代套版頁面 | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `hallmark` — 反 AI 罐頭感的設計技能，讓新網站與新頁面看起來是設計過的、不是生成的；另有 `redesign <path>`、`audit <path>` 模式；內建靜態檢查，有 Puppeteer 與 Chrome 時再加上瀏覽器檢查 | `npx skills add Nutlope/hallmark --skill hallmark` |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | `better-interface`、`better-ui`、`better-accessibility`、`interface-review` — Jakub Krehel 的介面技能：一次跨無障礙、版面、文案、字體排印、色彩、UI 打磨、動態的排序報告；圓角、視覺對齊、陰影、icon 狀態的精確數值；依 WCAG 2.2 修正鍵盤、焦點與 ARIA；檢查 branch 或 PR 帶進來的介面退步（另有 `better-typography`、`better-colors`、`better-motion` 等） | `npx skills add jakubkrehel/skills --skill better-interface` |

---

## 動畫 Animation

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [cloudai-x/threejs-skills](https://github.com/cloudai-x/threejs-skills) | `threejs-animation` — Three.js 動畫系統（AnimationClip、AnimationMixer、骨骼動畫、Morph Target、動畫混合） | `npx skills add cloudai-x/threejs-skills --skill threejs-animation` |
| [mblode/agent-skills](https://github.com/mblode/agent-skills) | `ui-animation` — UI 動畫規範：僅使用 `transform`/`opacity`、200-300ms 時機、prefers-reduced-motion、CSS-first 原則 | `npx skills add mblode/agent-skills --skill ui-animation` |
| [patricio0312rev/skills](https://github.com/patricio0312rev/skills) | `framer-motion-animator` — Framer Motion 完整動畫開發（variants、stagger、page transitions、scroll、gesture、a11y） | `npx skills add patricio0312rev/skills --skill framer-motion-animator` |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) 🔺 官方 | `gsap-core`、`gsap-timeline`、`gsap-scrolltrigger`、`gsap-plugins`、`gsap-react`、`gsap-frameworks`、`gsap-performance`、`gsap-utils` — GSAP 官方技能：tween 與 easing、timeline、ScrollTrigger、外掛（Flip、Draggable、ScrollSmoother）、React `useGSAP`、Vue/Svelte 生命週期、效能 | `npx skills add greensock/gsap-skills` |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `emil-design-eng`、`animate`、`review-animations`、`improve-animations`、`animation-performance`、`interrupt-ui` — Emil Kowalski 的設計工程技能：UI 打磨與互動細節、做出手感對的動畫、動態程式碼審查與稽核、影格預算內的效能、可中斷的動畫 | `npx skills add emilkowalski/skills --skill emil-design-eng` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-react-view-transitions` — React View Transition API（`<ViewTransition>`、`addTransitionType`、view-transition 偽元素）：頁面與路由轉場、共享元素、進出場、列表重新排序、Next.js 整合 | `npx skills add vercel-labs/agent-skills --skill vercel-react-view-transitions` |
| [motiondivision/ai-kit](https://github.com/motiondivision/ai-kit) 🔺 官方 | `motion`、`animate`、`css-spring`、`performance-audit`、`upgrade` — Motion（前身為 Framer Motion）官方 AI Kit：以 CSS 或 Motion 在 JS/React/Vue 加上動畫、以 `linear()` 產生 CSS spring easing、MotionScore 動畫效能稽核（Motion+）、從 framer-motion 或 GSAP 升級遷移；`npx motion-ai` 會安裝 `/motion` skill，並設定由 Motion 託管、負責提供這些 skill 的 MCP 伺服器 | `npx motion-ai` |
| [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | `motion-design` — UI 動態設計原則：時間、easing、動作編排與迪士尼動畫原則，套用在轉場、微互動、載入狀態與捲動效果；可搭配 CSS、Framer Motion、GSAP、Lottie 等任何動畫系統 | `npx skills add LottieFiles/motion-design-skill --skill motion-design` |
| [cloudai-x/threejs-skills](https://github.com/cloudai-x/threejs-skills) | `threejs-fundamentals`、`threejs-react-three-fiber` — 新版 three.js 的基礎設定（場景、相機、renderer、動畫迴圈、資源清理），支援 WebGL 與 WebGPU/TSL；以及用 React Three Fiber 與 drei 在 React 建立 three.js 場景 | `npx skills add cloudai-x/threejs-skills --skill threejs-fundamentals` |
| [pixijs/pixijs-skills](https://github.com/pixijs/pixijs-skills) 🔺 官方 | `pixijs`、`pixijs-3d`、`pixijs-sound` — 用於 2D canvas 應用與遊戲的 PixiJS v8 參考：場景圖、sprite、繪圖、文字、素材、事件、濾鏡、效能、v7 遷移；另含 PixiJS 3D 與音效擴充 | `npx skills add pixijs/pixijs-skills --skill pixijs` |

---

## 測試 Testing

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | `agent-browser` — 快速、持久的瀏覽器自動化，支援 15+ 指令類別（導航、快照、互動、資料擷取、截圖、JS 執行）；支援 headless、headed 與遠端雲端瀏覽器 | `npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `chrome-devtools` — 透過 Chrome DevTools Protocol 儷聯，支援專家級瀏覽器自動化與除錯：導航、互動、console/網路檢测、JS 執行、效能追蹤與 Core Web Vitals 分析 | `npx skills add github/awesome-copilot --skill chrome-devtools` |
| [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | `playwright-skill` — 模型驅動的瀏覽器自動化：Claude 自主撰寫並執行自訂 Playwright 程式碼進行測試與驗證（可見瀏覽器、漸進式揭露、安全清理） | `npx skills add lackeyjb/playwright-skill` |
| [anthropics/skills](https://github.com/anthropics/skills) 🔺 官方 | `webapp-testing` — 以 Python Playwright 測試本地 Web App（含 `with_server.py` helper、reconnaissance-then-action 模式） | `npx skills add anthropics/skills --skill webapp-testing` |
| [currents-dev/playwright-best-practices-skill](https://github.com/currents-dev/playwright-best-practices-skill) 🔺 官方 | `playwright-best-practices` — Playwright E2E、component、API、visual regression、a11y 測試最佳實踐 | `npx skills add currents-dev/playwright-best-practices-skill` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `playwright-generate-test` — Playwright 測試程式碼生成 | `npx skills add github/awesome-copilot --skill playwright-generate-test` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `playwright-explore-website` — Playwright 網站探索自動化 | `npx skills add github/awesome-copilot --skill playwright-explore-website` |
| [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) 🔺 官方 | `playwright-cli` — Microsoft 官方 Playwright CLI 技能 | `npx skills add microsoft/playwright-cli --skill playwright-cli` |
| [wshobson/agents](https://github.com/wshobson/agents) | `e2e-testing-patterns` — E2E 測試模式與最佳實踐 | `npx skills add wshobson/agents --skill e2e-testing-patterns` |
| [LambdaTest/agent-skills](https://github.com/LambdaTest/agent-skills) 🔺 官方 | Selenium、Playwright、Cypress、WebdriverIO、Puppeteer 等多框架測試技能 | `cp -r agent-skills/playwright-skill .claude/skills/` |
| [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) | `web-quality-audit` — 以證據為本、基於 Lighthouse 和 Core Web Vitals 的網頁品質稽核（效能、無障礙 WCAG 2.2、SEO、最佳實踐、agentic browsing）；另有 `performance`、`core-web-vitals`、`accessibility`、`seo`、`best-practices` 子技能 | `npx skills add addyosmani/web-quality-skills` |
| [cloudflare/skills](https://github.com/cloudflare/skills) | `web-perf` — 從 Chrome DevTools trace 稽核、診斷並優化載入與互動效能、Core Web Vitals、Lighthouse 效能分數（需要 Chrome DevTools MCP） | `npx skills add cloudflare/skills --skill web-perf` |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) 🔺 官方 | `chrome-devtools`、`a11y-debugging`、`debug-optimize-lcp`、`memory-leak-debugging`、`chrome-devtools-cli` — Chrome DevTools MCP 官方技能：除錯與瀏覽器自動化、依 web.dev 指引做無障礙稽核、LCP 診斷與優化、追查記憶體洩漏 | `npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools` |
| [storybookjs/skills](https://github.com/storybookjs/skills) 🔺 官方 | `write-stories`、`test-stories`、`ui-review`、`component-docs`、`storybook-setup`、`storybook-upgrade` — Storybook 官方技能：撰寫 story 的規則（狀態、play functions、mock）、含無障礙檢查的 story 測試、視覺化 UI 審查頁、元件文件查詢、安裝設定與升級 | `npx skills add storybookjs/skills --skill write-stories` |
| [cypress-io/ai-toolkit](https://github.com/cypress-io/ai-toolkit) 🔺 官方 | `cypress-author`、`cypress-explain`、`cypress-docs`、`cypress-tap` — Cypress 官方技能：建立、更新與修正 E2E 與元件測試（含不穩定的 flaky 測試）、解說與審查測試、查詢官方文件、用 `cypress tap` 操作 `cypress open` 工作階段來重跑 spec、檢查 log 與 DOM（另有 `cypress-cloud-cli`、`cypress-cloud-mcp`） | `npx skills add cypress-io/ai-toolkit` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `browser-testing-with-devtools` — 透過 Chrome DevTools MCP 在真實瀏覽器中測試：檢查 DOM、擷取 console 錯誤、分析網路請求、效能分析，並用執行期資料驗證畫面（需要 Chrome DevTools MCP） | `npx skills add addyosmani/agent-skills --skill browser-testing-with-devtools` |
| [antfu/skills](https://github.com/antfu/skills) | `vitest` — Vitest 參考：test 與 expect API、mock、fixtures、快照、覆蓋率、篩選、並行執行、設定（Anthony Fu 維護） | `npx skills add antfu/skills --skill vitest` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `accessibility-engineering` — 用 axe-core、pa11y 與人工檢查，依 WCAG 2.2 AA 稽核既有介面，排定問題優先順序並修正已確認的違規 | `npx skills add addyosmani/agent-skills --skill accessibility-engineering` |

---

## 程式碼品質 Code Quality

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [sanyuan0704/sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills) | `code-review-expert` — 涵蓋 SOLID 原則、資安掃描（XSS、注入、SSRF）、效能（N+1、快取）、錯誤處理的完整程式碼審查；P0-P3 嚴重度，修復前向使用者確認 | `npx skills add sanyuan0704/sanyuan-skills --path skills/code-review-expert` |
| [awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill) | `code-review-skill` — 11+ 語言/框架指南（React 19、Vue 3.5、TypeScript、Java、Go、Rust、C/C++、CSS、架構、效能）；四階段審查流程；6 級嚴重度標籤（blocking → praise）；漸進式載入（核心約 190 行 + 按需加載參考文件） | `git clone https://github.com/awesome-skills/code-review-skill ~/.claude/skills/code-review-skill` |
| [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist) | `frontend-checklist-global` — 用單一入口，依 Front-End Checklist 完整規則庫稽核前端 codebase（HTML、CSS、JavaScript、React/Next.js、無障礙、效能、SEO、資安、圖片、隱私、i18n、測試）；另有約 390 個單條規則技能（如 `https`、`accessible-tables`）可個別安裝 | `npx skills add thedaviddias/Front-End-Checklist --skill frontend-checklist-global` |
| [haydenbleasel/ultracite](https://github.com/haydenbleasel/ultracite) 🔺 官方 | `ultracite` — 設定、執行、排解與升級 Ultracite 的 JavaScript/TypeScript lint 與格式化預設組合（支援 Oxlint、Biome、ESLint、Bun），並遵循其程式碼規範 | `npx skills add haydenbleasel/ultracite --skill ultracite` |
| [fallow-rs/fallow-skills](https://github.com/fallow-rs/fallow-skills) 🔺 官方 | `fallow`、`fallow-review` — 找出 TypeScript/JavaScript codebase 中的無用程式碼、未使用的相依套件、重複程式碼、循環 import、複雜度熱點與架構違規，並依影響範圍審查變更（需要 `fallow` CLI） | `npx skills add fallow-rs/fallow-skills --skill fallow` |

---

## TypeScript

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [bmad-labs/skills](https://github.com/bmad-labs/skills) | `typescript-clean-code` — TypeScript clean code 模式、架構規範、重構指引、PR review 原則 | `npx skills add bmad-labs/skills --skill typescript-clean-code` |
| [bmad-labs/skills](https://github.com/bmad-labs/skills) | `typescript-unit-testing` — TS/NestJS 單元測試（Jest、DeepMocked、mongodb-memory-server、pg-mem、Kafka、Redis） | `npx skills add bmad-labs/skills --skill typescript-unit-testing` |
| [bmad-labs/skills](https://github.com/bmad-labs/skills) | `typescript-e2e-testing` — TypeScript E2E 測試策略與 TDD 流程 | `npx skills add bmad-labs/skills --skill typescript-e2e-testing` |
| [SpillwaveSolutions/mastering-typescript-skill](https://github.com/SpillwaveSolutions/mastering-typescript-skill) | `mastering-typescript` — 企業級 TypeScript 5.9+：泛型、映射型別、條件型別、satisfies 運算子、Zod 驗證、React + NestJS 整合、現代工具鏈（Vite 7、pnpm、ESLint 9） | `npx skills add SpillwaveSolutions/mastering-typescript-skill --skill mastering-typescript` |
| [wshobson/agents](https://github.com/wshobson/agents) | `typescript-advanced-types` — TypeScript 進階型別系統：泛型、條件型別、映射型別、樣板字面值型別與 utility types，用來寫出可重用、型別安全的型別工具 | `npx skills add wshobson/agents --skill typescript-advanced-types` |

---

## 建置工具 Build Tools

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [antfu/skills](https://github.com/antfu/skills) | `vite` — Vite 建置工具最佳實踐（Anthony Fu 維護） | `npx skills add antfu/skills --skill vite` |
| [antfu/skills](https://github.com/antfu/skills) | `vitepress` — VitePress 靜態網站產生器 | `npx skills add antfu/skills --skill vitepress` |
| [wshobson/agents](https://github.com/wshobson/agents) | `monorepo-management` — Monorepo 管理最佳實踐 | `npx skills add wshobson/agents --skill monorepo-management` |
| [nrwl/nx-ai-agents-config](https://github.com/nrwl/nx-ai-agents-config) 🔺 官方 | Nx workspace 探索、程式碼產生、任務執行、CI 監控 | `npx skills add nrwl/nx-ai-agents-config` |
| [vercel/turborepo](https://github.com/vercel/turborepo) 🔺 官方 | Task pipelines、快取、remote cache、CI 最佳化 | `npx skills add vercel/turborepo` |

---

## 影片製作 Video

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [remotion-dev/skills](https://github.com/remotion-dev/skills) 🔺 官方 | `remotion-best-practices` — React 影片製作；作為入口，導向各個 Remotion 官方技能（建立專案、markup 與動畫、字幕、地圖、渲染、Studio、升級） | `npx skills add remotion-dev/skills` |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `remotion` — Stitch + Remotion 影片製作 | `npx skills add google-labs-code/stitch-skills --skill remotion` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) 🔺 官方 | `hyperframes` — 用 HyperFrames 以 HTML/CSS 製作、編輯、加上動畫並渲染影片（產品發表片、解說影片、字幕、圖表、標題卡） | `npx skills add heygen-com/hyperframes --skill hyperframes` |
| [Chrixtia/open-mograph](https://github.com/Chrixtia/open-mograph) | `open-mograph`, `open-mograph-production-team`, `open-mograph-repo-launch`, `open-mograph-shorts`, `open-mograph-dataviz`, `open-mograph-web-canvas` — Six agent skills that turn a brief into editable motion graphics with Remotion, Three.js and HTML Canvas (storyboards, VFX/CGI, sound, QA review) | `npx skills add Chrixtia/open-mograph` |

---

## 認證 Auth

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [better-auth/skills](https://github.com/better-auth/skills) 🔺 官方 | `better-auth-best-practices` — Better Auth 認證最佳實踐（23K 安裝） | `npx skills add better-auth/skills --skill better-auth-best-practices` |
| [clerk/skills](https://github.com/clerk/skills) 🔺 官方 | `clerk-nextjs-patterns` — Clerk + Next.js 認證整合模式（3.7K 安裝） | `npx skills add clerk/skills --skill clerk-nextjs-patterns` |
|  | `clerk` — Clerk 核心認證功能 | `npx skills add clerk/skills --skill clerk` |
|  | `clerk-setup` — Clerk 初始設定 | `npx skills add clerk/skills --skill clerk-setup` |
| [auth0/agent-skills](https://github.com/auth0/agent-skills) 🔺 官方 | `auth0` — 單一 Auth0 技能（取代原本依框架拆分的技能）：登入登出、session 與 token、路由與 API 保護、MFA、passkeys、SSO、Organizations、RBAC、Universal Login | `npx skills add auth0/agent-skills --skill auth0` |

---

## ORM / 資料庫

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [prisma/skills](https://github.com/prisma/skills) 🔺 官方 | `prisma-cli`、`prisma-client-api`、`prisma-upgrade-v7`、`prisma-orm-setup`、`prisma-postgres-setup` | `npx skills add prisma/skills` |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) 🔺 官方 | Postgres 最佳實踐、Edge Functions、RLS（34.7K 安裝） | `npx skills add supabase/agent-skills` |
| [convex/agent-skills](https://github.com/convex/agent-skills) 🔺 官方 | Convex 即時資料庫最佳實踐 | `npx skills add convex/agent-skills` |

---

## Mobile / React Native

| 儲存庫 | 技能 | 安裝指令 |
|---|---|---|
| [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) 🔺 官方 | `react-native-best-practices` — 16 規則、7 章節（效能、架構、平台特定） | `npx skills add callstackincubator/agent-skills --skill react-native-best-practices` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) 🔺 官方 | `vercel-react-native-skills` — Vercel 版 React Native 與 Expo 最佳實踐（列表效能、動畫、原生模組） | `npx skills add vercel-labs/agent-skills --skill vercel-react-native-skills` |
| [expo/skills](https://github.com/expo/skills) 🔺 官方 | Expo 開發最佳實踐 | `npx skills add expo/skills` |
| [software-mansion-labs/skills](https://github.com/software-mansion-labs/skills) 🔺 官方 | `react-native-best-practices` — Software Mansion 針對 New Architecture 的正式環境 React Native / Expo 指引，含 Reanimated 動畫、Gesture Handler、worklets 多執行緒、SVG、音訊與裝置端 AI 子指南 | `npx skills add software-mansion-labs/skills --skill react-native-best-practices` |
| [callstack/react-native-testing-library](https://github.com/callstack/react-native-testing-library) 🔺 官方 | `react-native-testing` — 以 React Native Testing Library v13/v14 撰寫、審查與修正 React Native 元件測試：render、screen、queries、Jest matchers、userEvent、fireEvent、waitFor、非同步寫法 | `npx skills add callstack/react-native-testing-library --skill react-native-testing` |
| [callstack/agent-device](https://github.com/callstack/agent-device) 🔺 官方 | `agent-device` — 讓 agent 操作 iOS、Android 模擬器與實機：開啟 App、點擊、輸入、捲動、擷取畫面快照、蒐集證據，並除錯 React Native 畫面（需要 `agent-device` CLI） | `npx skills add callstack/agent-device --skill agent-device` |

---

## 技能管理工具

| 工具 | 說明 | 連結 |
|---|---|---|
| **skills** (Vercel) | 官方 CLI，`npx skills add/remove/list`，支援 38+ 代理 | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| **[skills.sh](skills.sh)** | 技能目錄與排行榜 | [skills.sh](skills.sh) |
| **@tanstack/intent** | npm 內建技能發佈系統——技能隨套件版本同步更新 | [tanstack.com/intent](tanstack.com/intent) |
| **skillkit** | 跨 44+ 代理的通用技能管理器 | [rohitg00/skillkit](https://github.com/rohitg00/skillkit) |
