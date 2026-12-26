# Awesome Frontend Agent Skills

A curated list of frontend-related Agent Skills repositories that include a `SKILL.md` file. Most can be installed via `npx skills add`.

> **Not included:** llms.txt, .cursorrules, AGENTS.md, CLAUDE.md and other formats.

[English](./README.md) | [繁體中文](./README-zh-TW.md)

Want to add a skill? See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Table of Contents

- [Installation](#installation)
- [Frameworks](#frameworks)
- [UI Component Libraries](#ui-component-libraries)
- [Design](#design)
- [Animation](#animation)
- [Testing](#testing)
- [Code Quality](#code-quality)
- [TypeScript](#typescript)
- [Build Tools](#build-tools)
- [Video](#video)
- [Auth](#auth)
- [ORM / Database](#orm--database)
- [Mobile / React Native](#mobile--react-native)
- [Skill Management Tools](#skill-management-tools)

---

## Installation

All skills can be installed via the [Vercel Skills CLI](https://github.com/vercel-labs/skills):

```
# Install a specific skill
npx skills add <owner/repo> --skill <skill-name>

# List all skills in a repository
npx skills add <owner/repo> --list

# Install to specific agents
npx skills add <owner/repo> --skill <name> -a claude-code -a cursor

# Install to all agents
npx skills add <owner/repo> --all
```

---

## Frameworks

### General Frontend

| Repository | Skill | Install |
|---|---|---|
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `frontend-ui-engineering` — Component architecture, design systems, state management, responsive design, WCAG 2.1 AA accessibility; auto-triggers when building or modifying user-facing interfaces | `npx skills add addyosmani/agent-skills --skill frontend-ui-engineering` |
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | `modern-web-guidance` — Chrome team's searchable guide to current web-platform best practices for HTML/CSS/client-side JS (dialogs/popovers, anchor positioning, container queries, view transitions, forms, Core Web Vitals, accessibility); steers agents away from outdated patterns | `npx skills add GoogleChrome/modern-web-guidance --skill modern-web-guidance` |
| [vojtaholik/good-css](https://github.com/vojtaholik/good-css) | `good-css` — Modern CSS techniques that replace breakpoint ladders, wrapper elements and scripts: layout, spacing, text and media, interaction states, motion, dialogs/popovers, scrolling; works with plain CSS, Tailwind, StyleX or CSS-in-JS, with browser-support notes | `npx skills add vojtaholik/good-css --skill good-css` |

### React

| Repository | Skill | Install |
|---|---|---|
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) 🔺 Official | `vercel-react-best-practices` — 62 rules across 8 categories (waterfall elimination, bundle optimization, server-side performance, re-render optimization, etc.) | `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-composition-patterns` — React composition patterns that scale: replace boolean-prop proliferation with compound components, render props and context providers; reusable component APIs; React 19 API changes | `npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns` |
| [millionco/react-doctor](https://github.com/millionco/react-doctor) | `react-doctor` — Scans your React codebase for security, performance, correctness, and architecture issues. Outputs a 0–100 score with actionable diagnostics (`npx react-doctor@latest . --verbose --diff`) | `npx skills add millionco/react-doctor --skill react-doctor` |
| [wshobson/agents](https://github.com/wshobson/agents) | `react-state-management` — Comprehensive guide to React state management: Zustand, Redux Toolkit, Jotai, React Query, URL State — decision criteria and patterns | `npx skills add wshobson/agents --skill react-state-management` |
| [softaworks/agent-toolkit](https://github.com/softaworks/agent-toolkit) | `react-dev` — React 19 TypeScript type-safety guide (component patterns, event handlers, hook types, generic components, Server Components, TanStack Router integration) | `npx skills add softaworks/agent-toolkit --skill react-dev` |

### Angular

| Repository | Skill | Install |
|---|---|---|
| [angular/skills](https://github.com/angular/skills) 🔺 Official | `angular-developer` — Angular code generation and architecture guidance: signals (linkedSignal, resource, httpResource), forms, DI, routing, SSR/hydration, accessibility, styling, testing, CLI tooling | `npx skills add angular/skills --skill angular-developer` |
|  | `angular-new-app` — Create a new Angular app with the Angular CLI using modern defaults | `npx skills add angular/skills --skill angular-new-app` |

> 📌 Maintained by the Angular team; checks the project's Angular version before giving guidance.

### Vue

| Repository | Skill | Install |
|---|---|---|
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-best-practices` — Vue development best practices | `npx skills add vuejs-ai/skills --skill vue-best-practices` |
| [antfu/skills](https://github.com/antfu/skills) | `vue` — Vue development skill (maintained by Anthony Fu) | `npx skills add antfu/skills --skill vue` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-debug-guides` — Vue debugging guides | `npx skills add vuejs-ai/skills --skill vue-debug-guides` |
| [vueuse/skills](https://github.com/vueuse/skills) 🔺 Official | `vueuse-functions` — VueUse composable function best practices | `npx skills add vueuse/skills --skill vueuse-functions` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-pinia-best-practices` — Pinia state management best practices | `npx skills add vuejs-ai/skills --skill vue-pinia-best-practices` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `create-adaptable-composable` — Reusable composable design patterns | `npx skills add vuejs-ai/skills --skill create-adaptable-composable` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-router-best-practices` — Vue Router 4 patterns: navigation guards, route params, route-component lifecycle interactions | `npx skills add vuejs-ai/skills --skill vue-router-best-practices` |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | `vue-testing-best-practices` — Vue testing with Vitest and Vue Test Utils: component tests, mocking, testing patterns, Playwright for E2E | `npx skills add vuejs-ai/skills --skill vue-testing-best-practices` |

> 📌 Vue.js has no official SKILL.md yet, but high-quality community skills are available.

### Next.js

| Repository | Skill | Install |
|---|---|---|
| [vercel/next.js](https://github.com/vercel/next.js/tree/canary/skills) 🔺 Official | `next-performance`, `next-cache-components-adoption`, `next-cache-components-optimizer`, `next-partial-prefetching-adoption`, `next-partial-prefetching-optimizer`, `next-bundle-optimizer`, `next-dev-loop` — Workflow skills shipped in the Next.js repo: diagnose slow routes, adopt Cache Components and Partial Prefetching, shrink client bundles, verify changes in a running app | `npx skills add vercel/next.js` |
| [wshobson/agents](https://github.com/wshobson/agents) | `nextjs-app-router-patterns` — Full App Router patterns: Server Components, Server Actions, Parallel Routes, Streaming, Route Handlers | `npx skills add wshobson/agents --skill nextjs-app-router-patterns` |

### Nuxt

| Repository | Skill | Install |
|---|---|---|
| [antfu/skills](https://github.com/antfu/skills) | `nuxt` — Nuxt development best practices (maintained by Anthony Fu) | `npx skills add antfu/skills --skill nuxt` |
| [nuxt/ui](https://github.com/nuxt/ui) 🔺 Official | `nuxt-ui` — Nuxt UI component development | `npx skills add nuxt/ui --skill nuxt-ui` |
| [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) | `nuxt` — Comprehensive Nuxt framework development skill | `npx skills add onmax/nuxt-skills --skill nuxt` |
| [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) | `reka-ui` — Reka UI component library (headless Vue components) | `npx skills add onmax/nuxt-skills --skill reka-ui` |
| [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) | `nuxt-ui` — Nuxt UI integration | `npx skills add onmax/nuxt-skills --skill nuxt-ui` |

### Svelte / SvelteKit

| Repository | Skill | Install |
|---|---|---|
| [sveltejs/ai-tools](https://github.com/sveltejs/ai-tools) 🔺 Official | `svelte-code-writer` — Svelte code generation (maintained by the official team) | `npx skills add sveltejs/ai-tools --skill svelte-code-writer` |
|  | `svelte-core-bestpractices` — Writing fast, robust, modern Svelte code: reactivity, event handling, styling, library integration | `npx skills add sveltejs/ai-tools --skill svelte-core-bestpractices` |

### Solid

| Repository | Skill | Install |
|---|---|---|
| [solidjs/solid](https://github.com/solidjs/solid) 🔺 Official | `solid-2.0`, `reactivity-diagnostics`, `server-components`, `agent-loops` — Solid 2.0 primer for agents (the API differs from Solid 1.x and from React), fixes for dev diagnostic codes like `STRICT_READ_UNTRACKED`, server component and slot rules for `@solidjs/web`, verifying generated code with `@solidjs/diagnostics` artifacts | `npx skills add solidjs/solid --skill solid-2.0` |

> 📌 Targets Solid 2.0. The `solid-2.0` primer also ships inside the `solid-js` npm package (`node_modules/solid-js/skills/solid-2.0/`).

### TanStack

| Repository | Skill | Install |
|---|---|---|
| [deckardger/tanstack-agent-skills](https://github.com/deckardger/tanstack-agent-skills) | `tanstack-start-best-practices` — TanStack Start full-stack framework best practices | `npx skills add deckardger/tanstack-agent-skills --skill tanstack-start-best-practices` |
| [deckardger/tanstack-agent-skills](https://github.com/deckardger/tanstack-agent-skills) | `tanstack-query-best-practices` — TanStack Query best practices | `npx skills add deckardger/tanstack-agent-skills --skill tanstack-query-best-practices` |

### Remix / React Router

| Repository | Skill | Install |
|---|---|---|
| [remix-run/react-router](https://github.com/remix-run/react-router) 🔺 Official | `react-router` — React Router in Framework, Data, Declarative and RSC modes: routes, loaders, actions, forms, fetchers, pending UI, SSR/SPA/pre-rendering, middleware, upgrades | `npx skills add remix-run/react-router --skill react-router` |

---

## UI Component Libraries

| Repository | Skill | Install |
|---|---|---|
| [shadcn/ui](https://ui.shadcn.com/docs/skills) 🔺 Official | `shadcn` — Project detection (isRSC, Tailwind version, iconLibrary), strict composition rules (FieldGroup, semantic colors, gap layout, icon `data-icon`), CLI workflow | `npx shadcn@latest add skills` |
| [wshobson/agents](https://github.com/wshobson/agents) | `tailwind-design-system` — Tailwind v4 CSS-first design system (`@theme` config, CVA components, Compound Components, dark mode, native CSS animations) | `npx skills add wshobson/agents --skill tailwind-design-system` |
| [giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit) | `shadcn-ui` — Complete shadcn/ui guide (Radix UI, Zod form validation, charts, controlled components) | `npx skills add giuseppe-trisciuoglio/developer-kit --skill shadcn-ui` |
| [jezweb/claude-skills](https://github.com/jezweb/claude-skills) | `tailwind-theme-builder` — Tailwind v4 + shadcn/ui theming setup: CSS variables via `@theme inline`, dark mode toggle, v3 → v4 migration fixes (Claude Code only) | `npx skills add jezweb/claude-skills --skill tailwind-theme-builder` |
| [vercel/components.build](https://github.com/vercel/components.build) 🔺 Official | `building-components` — Vercel component building guide | `npx skills add vercel/components.build --skill building-components` |
| [mui/material-ui](https://github.com/mui/material-ui) 🔺 Official | `material-ui-styling`, `material-ui-theming`, `material-ui-nextjs`, `material-ui-tailwind` — Official MUI guidance: sx vs styled vs theme overrides, createTheme/colorSchemes/CSS variables, Next.js App Router integration, Tailwind v4 cascade layers | `npx skills add mui/material-ui --skill material-ui-styling` |
| [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) 🔺 Official | `chakra-ui-builder`, `chakra-ui-migrate`, `chakra-ui-refactor` — Build Chakra UI v3 components and themes (tokens, semantic tokens, recipes), migrate v2 → v3, convert Tailwind/CSS Modules/styled-components code to Chakra | `npx skills add chakra-ui/chakra-ui --skill chakra-ui-builder` |
| [vercel/ai-elements](https://github.com/vercel/ai-elements) 🔺 Official | `ai-elements` — Build AI chat interfaces with AI Elements components (built on shadcn/ui): conversations, messages, tool displays, prompt inputs | `npx skills add vercel/ai-elements --skill ai-elements` |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) 🔺 Official | `ui-sdk` — Build interfaces with ui-sdk's unstyled components in React, Vue, Svelte, Solid, Angular or web components: compose components, create missing ones from `@ui-sdk/core` behaviors, expose the UI to agents (WebMCP), test keyboard, focus, ARIA, SSR and RTL | `npx skills add vercel-labs/ui --skill ui-sdk` |
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) 🔺 Official | `migrate-radix-to-base` — Migrate React components from Radix UI to Base UI, one component at a time or the whole project, including switching a shadcn/ui project's base library | `npx skills add shadcn-ui/ui --skill migrate-radix-to-base` |
| [heroui-inc/heroui](https://github.com/heroui-inc/heroui) 🔺 Official | `heroui-react`, `heroui-theming`, `heroui-migration`, `heroui-native` — Build with HeroUI v3 (Tailwind CSS v4 + React Aria): component docs lookup, CSS-only themes and design tokens, v2 → v3 migration, HeroUI Native for React Native | `npx skills add heroui-inc/heroui --skill heroui-react` |
| [saadeghi/daisyui](https://github.com/saadeghi/daisyui) 🔺 Official | `daisyui` — daisyUI 5 reference for Tailwind CSS 4: per-component class names and markup, semantic colors, themes, install and config | `npx skills add saadeghi/daisyui --skill daisyui` |
| [ant-design/ant-design-cli](https://github.com/ant-design/ant-design-cli) 🔺 Official | `antd` — Look up Ant Design v4/v5/v6 props, demos, design tokens and semantic classNames offline, debug and analyze antd usage, migrate between major versions (uses the `@ant-design/cli` npm package) | `npx skills add ant-design/ant-design-cli --skill antd` |
| [huntabyte/shadcn-svelte](https://github.com/huntabyte/shadcn-svelte) 🔺 Official | `shadcn-svelte` — Add, compose, style and debug shadcn-svelte components in Svelte projects: CLI workflow, import conventions, form and styling rules, design-system presets | `npx skills add huntabyte/shadcn-svelte --skill shadcn-svelte` |
| [resend/react-email](https://github.com/resend/react-email) 🔺 Official | `react-email` — Build HTML email templates with React components and Tailwind, preview and render them to HTML, embed the React Email visual editor (sending through Resend is optional and needs an account) | `npx skills add resend/react-email --skill react-email` |

---

## Design

| Repository | Skill | Install |
|---|---|---|
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max` — 50+ styles, 161 color combos, 57 font pairings, 99 UX principles, 25 chart types; supports `--design-system`/`--domain`/`--stack` queries | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `web-design-reviewer` — Web design review and feedback | `npx skills add github/awesome-copilot --skill web-design-reviewer` |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `impeccable` — Design vocabulary for coding agents: design, redesign, critique, audit, polish or animate a frontend (sites, dashboards, app UI, components, native screens, DESIGN.md), with curated anti-patterns against generic AI UI | `npx skills add pbakaus/impeccable --skill impeccable` |
| [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) 🔺 Official | `figma-design-to-code`, `figma-implement-motion`, `figma-code-connect`, `figma-generate-library` — Official Figma MCP skills: implement Figma designs as code, turn Figma motion into production animation code, map components with Code Connect, build a Figma design system from a codebase | `npx skills add figma/mcp-server-guide --skill figma-design-to-code` |
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design` — Anthropic's skill for distinctive, intentional visual design: aesthetic direction, typography, and choices that don't read as templated defaults | `npx skills add anthropics/skills --skill frontend-design` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `web-design-guidelines` — Review UI code against Vercel's Web Interface Guidelines (accessibility, UX, interaction details) | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `design-taste-frontend` — Anti-slop frontend skill: art direction, real imagery, one coherent visual system and a browser check instead of generic AI page patterns | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `hallmark` — Anti-AI-slop design skill for new websites and pages that look designed, not generated; `redesign <path>` and `audit <path>` modes; static checks, plus browser checks when Puppeteer and Chrome are available | `npx skills add Nutlope/hallmark --skill hallmark` |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | `better-interface`, `better-ui`, `better-accessibility`, `interface-review` — Jakub Krehel's interface skills: one ranked review across accessibility, layout, writing, typography, color, UI polish and motion; exact values for radius, optical alignment, shadows and icon states; WCAG 2.2 keyboard, focus and ARIA fixes; review a branch or PR for interface regressions (more: `better-typography`, `better-colors`, `better-motion`, …) | `npx skills add jakubkrehel/skills --skill better-interface` |

---

## Animation

| Repository | Skill | Install |
|---|---|---|
| [cloudai-x/threejs-skills](https://github.com/cloudai-x/threejs-skills) | `threejs-animation` — Three.js animation system (AnimationClip, AnimationMixer, skeletal animation, Morph Targets, animation blending) | `npx skills add cloudai-x/threejs-skills --skill threejs-animation` |
| [mblode/agent-skills](https://github.com/mblode/agent-skills) | `ui-animation` — UI animation rules: use only `transform`/`opacity`, 200–300ms timing, prefers-reduced-motion, CSS-first principles | `npx skills add mblode/agent-skills --skill ui-animation` |
| [patricio0312rev/skills](https://github.com/patricio0312rev/skills) | `framer-motion-animator` — Full Framer Motion guide (variants, stagger, page transitions, scroll, gestures, a11y) | `npx skills add patricio0312rev/skills --skill framer-motion-animator` |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) 🔺 Official | `gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-plugins`, `gsap-react`, `gsap-frameworks`, `gsap-performance`, `gsap-utils` — Official GSAP skills: tweens and easing, timelines, ScrollTrigger, plugins (Flip, Draggable, ScrollSmoother), React `useGSAP`, Vue/Svelte lifecycle, performance | `npx skills add greensock/gsap-skills` |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `emil-design-eng`, `animate`, `review-animations`, `improve-animations`, `animation-performance`, `interrupt-ui` — Emil Kowalski's design-engineering skills: UI polish and interaction details, building animations that feel right, motion code review and audits, frame-budget performance, interruptible animations | `npx skills add emilkowalski/skills --skill emil-design-eng` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-react-view-transitions` — React View Transition API (`<ViewTransition>`, `addTransitionType`, view-transition pseudo-elements): page and route transitions, shared elements, enter/exit, list reorder, Next.js integration | `npx skills add vercel-labs/agent-skills --skill vercel-react-view-transitions` |
| [motiondivision/ai-kit](https://github.com/motiondivision/ai-kit) 🔺 Official | `motion`, `animate`, `css-spring`, `performance-audit`, `upgrade` — Official Motion (formerly Framer Motion) AI Kit: animations in JS/React/Vue with CSS or Motion, CSS spring easing as `linear()`, MotionScore performance audits (Motion+), upgrades from framer-motion or GSAP; `npx motion-ai` installs the `/motion` skill and Motion's hosted MCP server, which serves the skills | `npx motion-ai` |
| [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | `motion-design` — Motion design principles for UI: timing, easing, choreography and Disney animation principles for transitions, micro-interactions, loading states and scroll effects; works with CSS, Framer Motion, GSAP, Lottie or any animation system | `npx skills add LottieFiles/motion-design-skill --skill motion-design` |
| [cloudai-x/threejs-skills](https://github.com/cloudai-x/threejs-skills) | `threejs-fundamentals`, `threejs-react-three-fiber` — Current three.js setup (scene, camera, renderer, animation loop, cleanup) on WebGL or WebGPU/TSL, and building three.js scenes in React with React Three Fiber and drei | `npx skills add cloudai-x/threejs-skills --skill threejs-fundamentals` |
| [pixijs/pixijs-skills](https://github.com/pixijs/pixijs-skills) 🔺 Official | `pixijs`, `pixijs-3d`, `pixijs-sound` — PixiJS v8 reference for 2D canvas apps and games: scene graph, sprites, graphics, text, assets, events, filters, performance, v7 migration; plus the PixiJS 3D and sound extensions | `npx skills add pixijs/pixijs-skills --skill pixijs` |

---

## Testing

| Repository | Skill | Install |
|---|---|---|
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | `agent-browser` — Fast, persistent browser automation with 15+ command categories: navigation, snapshots, interactions, data extraction, screenshots, JS evaluation; supports headless, headed, and remote cloud browsers | `npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `chrome-devtools` — Expert-level browser automation and debugging via Chrome DevTools Protocol: navigation, interaction, console/network inspection, JS evaluation, performance tracing, and Core Web Vitals analysis | `npx skills add github/awesome-copilot --skill chrome-devtools` |
| [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | `playwright-skill` — Model-invoked browser automation: Claude autonomously writes and executes custom Playwright code for testing and validation (visible browser, progressive disclosure, safe cleanup) | `npx skills add lackeyjb/playwright-skill` |
| [anthropics/skills](https://github.com/anthropics/skills) 🔺 Official | `webapp-testing` — Test local web apps with Python Playwright (includes `with_server.py` helper, reconnaissance-then-action pattern) | `npx skills add anthropics/skills --skill webapp-testing` |
| [currents-dev/playwright-best-practices-skill](https://github.com/currents-dev/playwright-best-practices-skill) 🔺 Official | `playwright-best-practices` — Playwright E2E, component, API, visual regression, and a11y testing best practices | `npx skills add currents-dev/playwright-best-practices-skill` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `playwright-generate-test` — Generate Playwright test code | `npx skills add github/awesome-copilot --skill playwright-generate-test` |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | `playwright-explore-website` — Automated website exploration with Playwright | `npx skills add github/awesome-copilot --skill playwright-explore-website` |
| [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) 🔺 Official | `playwright-cli` — Microsoft official Playwright CLI skill | `npx skills add microsoft/playwright-cli --skill playwright-cli` |
| [wshobson/agents](https://github.com/wshobson/agents) | `e2e-testing-patterns` — E2E testing patterns and best practices | `npx skills add wshobson/agents --skill e2e-testing-patterns` |
| [LambdaTest/agent-skills](https://github.com/LambdaTest/agent-skills) 🔺 Official | Multi-framework testing skills: Selenium, Playwright, Cypress, WebdriverIO, Puppeteer | `cp -r agent-skills/playwright-skill .claude/skills/` |
| [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) | `web-quality-audit` — Evidence-led web quality audit based on Lighthouse and Core Web Vitals (performance, accessibility WCAG 2.2, SEO, best practices, agentic browsing); companion skills `performance`, `core-web-vitals`, `accessibility`, `seo`, `best-practices` | `npx skills add addyosmani/web-quality-skills` |
| [cloudflare/skills](https://github.com/cloudflare/skills) | `web-perf` — Audit, diagnose and optimize loading and interaction performance, Core Web Vitals and Lighthouse performance scores from Chrome DevTools traces (requires Chrome DevTools MCP) | `npx skills add cloudflare/skills --skill web-perf` |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) 🔺 Official | `chrome-devtools`, `a11y-debugging`, `debug-optimize-lcp`, `memory-leak-debugging`, `chrome-devtools-cli` — Official Chrome DevTools MCP skills: debugging and browser automation, accessibility audits based on web.dev guidance, LCP diagnosis and optimization, memory-leak hunting | `npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools` |
| [storybookjs/skills](https://github.com/storybookjs/skills) 🔺 Official | `write-stories`, `test-stories`, `ui-review`, `component-docs`, `storybook-setup`, `storybook-upgrade` — Official Storybook skills: story-writing rules (states, play functions, mocks), story tests with accessibility checks, visual UI review pages, component docs lookup, setup and upgrades | `npx skills add storybookjs/skills --skill write-stories` |
| [cypress-io/ai-toolkit](https://github.com/cypress-io/ai-toolkit) 🔺 Official | `cypress-author`, `cypress-explain`, `cypress-docs`, `cypress-tap` — Official Cypress skills: create, update and fix E2E and component tests (including flaky ones), explain and review tests, look up the official docs, drive a `cypress open` session with `cypress tap` to rerun specs and inspect logs and the DOM (more: `cypress-cloud-cli`, `cypress-cloud-mcp`) | `npx skills add cypress-io/ai-toolkit` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `browser-testing-with-devtools` — Test in real browsers through Chrome DevTools MCP: inspect the DOM, capture console errors, analyze network requests, profile performance, verify visual output with runtime data (requires Chrome DevTools MCP) | `npx skills add addyosmani/agent-skills --skill browser-testing-with-devtools` |
| [antfu/skills](https://github.com/antfu/skills) | `vitest` — Vitest reference: test and expect APIs, mocking, fixtures, snapshots, coverage, filtering, concurrency, configuration (maintained by Anthony Fu) | `npx skills add antfu/skills --skill vitest` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `accessibility-engineering` — Audit existing interfaces for WCAG 2.2 AA with axe-core, pa11y and manual checks, triage the findings and fix verified violations | `npx skills add addyosmani/agent-skills --skill accessibility-engineering` |

---

## Code Quality

| Repository | Skill | Install |
|---|---|---|
| [sanyuan0704/sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills) | `code-review-expert` — Comprehensive code review with SOLID principles, security scan (XSS, injection, SSRF), performance (N+1, caching), error handling; P0–P3 severity, confirms with user before fixes | `npx skills add sanyuan0704/sanyuan-skills --path skills/code-review-expert` |
| [awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill) | `code-review-skill` — 11+ language/framework guides (React 19, Vue 3.5, TypeScript, Java, Go, Rust, C/C++, CSS, architecture, performance); four-phase review process; 6-tier severity labels (blocking → praise); progressive loading (~190 lines core + on-demand references) | `git clone https://github.com/awesome-skills/code-review-skill ~/.claude/skills/code-review-skill` |
| [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist) | `frontend-checklist-global` — Audit a frontend codebase against the full Front-End Checklist rule corpus (HTML, CSS, JavaScript, React/Next.js, accessibility, performance, SEO, security, images, privacy, i18n, testing) through one entry point; ~390 single-rule skills (e.g. `https`, `accessible-tables`) can be installed on their own | `npx skills add thedaviddias/Front-End-Checklist --skill frontend-checklist-global` |
| [haydenbleasel/ultracite](https://github.com/haydenbleasel/ultracite) 🔺 Official | `ultracite` — Set up, run, troubleshoot and upgrade the Ultracite lint and format preset for JavaScript/TypeScript on Oxlint, Biome, ESLint or Bun, and follow its code standards | `npx skills add haydenbleasel/ultracite --skill ultracite` |
| [fallow-rs/fallow-skills](https://github.com/fallow-rs/fallow-skills) 🔺 Official | `fallow`, `fallow-review` — Find dead code, unused dependencies, duplication, import cycles, complexity hotspots and architecture violations in TypeScript/JavaScript codebases, and review changes by blast radius (requires the `fallow` CLI) | `npx skills add fallow-rs/fallow-skills --skill fallow` |

---

## TypeScript

| Repository | Skill | Install |
|---|---|---|
| [bmad-labs/skills](https://github.com/bmad-labs/skills) | `typescript-clean-code` — TypeScript clean code patterns, architecture conventions, refactoring guidelines, and PR review principles | `npx skills add bmad-labs/skills --skill typescript-clean-code` |
| [bmad-labs/skills](https://github.com/bmad-labs/skills) | `typescript-unit-testing` — TS/NestJS unit testing with Jest, DeepMocked, mongodb-memory-server, pg-mem, Kafka, and Redis | `npx skills add bmad-labs/skills --skill typescript-unit-testing` |
| [bmad-labs/skills](https://github.com/bmad-labs/skills) | `typescript-e2e-testing` — TypeScript E2E testing strategy and TDD workflow | `npx skills add bmad-labs/skills --skill typescript-e2e-testing` |
| [SpillwaveSolutions/mastering-typescript-skill](https://github.com/SpillwaveSolutions/mastering-typescript-skill) | `mastering-typescript` — Enterprise-grade TypeScript 5.9+: generics, mapped types, conditional types, satisfies operator, Zod validation, React + NestJS integration, modern toolchain (Vite 7, pnpm, ESLint 9) | `npx skills add SpillwaveSolutions/mastering-typescript-skill --skill mastering-typescript` |
| [wshobson/agents](https://github.com/wshobson/agents) | `typescript-advanced-types` — TypeScript's advanced type system: generics, conditional types, mapped types, template literal types and utility types for reusable, type-safe type utilities | `npx skills add wshobson/agents --skill typescript-advanced-types` |

---

## Build Tools

| Repository | Skill | Install |
|---|---|---|
| [antfu/skills](https://github.com/antfu/skills) | `vite` — Vite build tool best practices (maintained by Anthony Fu) | `npx skills add antfu/skills --skill vite` |
| [antfu/skills](https://github.com/antfu/skills) | `vitepress` — VitePress static site generator | `npx skills add antfu/skills --skill vitepress` |
| [wshobson/agents](https://github.com/wshobson/agents) | `monorepo-management` — Monorepo management best practices | `npx skills add wshobson/agents --skill monorepo-management` |
| [nrwl/nx-ai-agents-config](https://github.com/nrwl/nx-ai-agents-config) 🔺 Official | Nx workspace exploration, code generation, task execution, CI monitoring | `npx skills add nrwl/nx-ai-agents-config` |
| [vercel/turborepo](https://github.com/vercel/turborepo) 🔺 Official | Task pipelines, caching, remote cache, CI optimization | `npx skills add vercel/turborepo` |

---

## Video

| Repository | Skill | Install |
|---|---|---|
| [remotion-dev/skills](https://github.com/remotion-dev/skills) 🔺 Official | `remotion-best-practices` — React-based video production; entry point that routes to the official Remotion skills (create, markup and animation, captions, maps, render, Studio, upgrade) | `npx skills add remotion-dev/skills` |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `remotion` — Stitch + Remotion video production | `npx skills add google-labs-code/stitch-skills --skill remotion` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) 🔺 Official | `hyperframes` — Make, edit, animate and render videos written in HTML/CSS with HyperFrames (launch films, explainers, captions, charts, title cards) | `npx skills add heygen-com/hyperframes --skill hyperframes` |
| [Chrixtia/open-mograph](https://github.com/Chrixtia/open-mograph) | `open-mograph`, `open-mograph-production-team`, `open-mograph-repo-launch`, `open-mograph-shorts`, `open-mograph-dataviz`, `open-mograph-web-canvas` — Six agent skills that turn a brief into editable motion graphics with Remotion, Three.js and HTML Canvas (storyboards, VFX/CGI, sound, QA review) | `npx skills add Chrixtia/open-mograph` |

---

## Auth

| Repository | Skill | Install |
|---|---|---|
| [better-auth/skills](https://github.com/better-auth/skills) 🔺 Official | `better-auth-best-practices` — Better Auth best practices | `npx skills add better-auth/skills --skill better-auth-best-practices` |
| [clerk/skills](https://github.com/clerk/skills) 🔺 Official | `clerk-nextjs-patterns` — Clerk + Next.js authentication integration patterns | `npx skills add clerk/skills --skill clerk-nextjs-patterns` |
|  | `clerk` — Core Clerk authentication | `npx skills add clerk/skills --skill clerk` |
|  | `clerk-setup` — Clerk initial setup | `npx skills add clerk/skills --skill clerk-setup` |
| [auth0/agent-skills](https://github.com/auth0/agent-skills) 🔺 Official | `auth0` — Single Auth0 skill (replaces the earlier per-framework skills): sign-in/out, sessions and tokens, route and API protection, MFA, passkeys, SSO, Organizations, RBAC, Universal Login | `npx skills add auth0/agent-skills --skill auth0` |

---

## ORM / Database

| Repository | Skill | Install |
|---|---|---|
| [prisma/skills](https://github.com/prisma/skills) 🔺 Official | `prisma-cli`, `prisma-client-api`, `prisma-upgrade-v7`, `prisma-orm-setup`, `prisma-postgres-setup` | `npx skills add prisma/skills` |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) 🔺 Official | Postgres best practices, Edge Functions, RLS | `npx skills add supabase/agent-skills` |
| [convex/agent-skills](https://github.com/convex/agent-skills) 🔺 Official | Convex real-time database best practices | `npx skills add convex/agent-skills` |

---

## Mobile / React Native

| Repository | Skill | Install |
|---|---|---|
| [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) 🔺 Official | `react-native-best-practices` — 16 rules, 7 chapters (performance, architecture, platform-specific) | `npx skills add callstackincubator/agent-skills --skill react-native-best-practices` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) 🔺 Official | `vercel-react-native-skills` — Vercel's React Native and Expo best practices (list performance, animations, native modules) | `npx skills add vercel-labs/agent-skills --skill vercel-react-native-skills` |
| [expo/skills](https://github.com/expo/skills) 🔺 Official | Expo development best practices | `npx skills add expo/skills` |
| [software-mansion-labs/skills](https://github.com/software-mansion-labs/skills) 🔺 Official | `react-native-best-practices` — Software Mansion's production React Native / Expo guidance on the New Architecture, with sub-guides for Reanimated animations, Gesture Handler, worklets multithreading, SVG, audio and on-device AI | `npx skills add software-mansion-labs/skills --skill react-native-best-practices` |
| [callstack/react-native-testing-library](https://github.com/callstack/react-native-testing-library) 🔺 Official | `react-native-testing` — Write, review and fix React Native component tests with React Native Testing Library v13/v14: render, screen, queries, Jest matchers, userEvent, fireEvent, waitFor, async patterns | `npx skills add callstack/react-native-testing-library --skill react-native-testing` |
| [callstack/agent-device](https://github.com/callstack/agent-device) 🔺 Official | `agent-device` — Drive iOS and Android simulators, emulators and devices from an agent: open apps, tap, type, scroll, take snapshots, collect evidence and debug React Native screens (requires the `agent-device` CLI) | `npx skills add callstack/agent-device --skill agent-device` |

---

## Skill Management Tools

| Tool | Description | Link |
|---|---|---|
| **skills** (Vercel) | Official CLI — `npx skills add/remove/list`, supports 38+ agents | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| **skills.sh** | Skill directory and leaderboard | [skills.sh](https://skills.sh) |
| **@tanstack/intent** | npm-native skill publishing — skills ship alongside package versions | [tanstack.com/intent](https://tanstack.com/intent) |
| **skillkit** | Universal skill manager across 44+ agents | [rohitg00/skillkit](https://github.com/rohitg00/skillkit) |
