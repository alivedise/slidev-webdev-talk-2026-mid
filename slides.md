---
theme: seriph
title: "WebDev Talk · 2026 Mid-Year"
info: |
  A mid-year state-of-the-stack for VSaaS web:
  the Oblivionis mini-portal, the API-client / auth / permission / device-client
  swarms, shadcn-vue, the VSaaS domain layer, and the streaming rewrite —
  plus how the AI harness, skills and commands fit in.
class: text-center
addons:
  - slidev-addon-excalidraw
drawings:
  persist: false
transition: slide-left
mdc: true
---

# WebDev Talk · 2026 Mid-Year

<div class="pt-8 opacity-70 text-sm">
Web Technology · 2026 mid-year review
</div>

---

# Agenda

<div class="grid grid-cols-2 gap-8 pt-6 text-sm">
<div>

### Web Session

- **Oblivionis** — the mini-portal
- **API Client SDK** — `api-client` · `auth` · `permission`
- **Device Client** — the MQTT control plane
- **shadcn-vue-components**
- **VSaaS Domain** — the data layer
- **Streaming** — the rewrite, now real
- **Core/Device** — the sunset plan

</div>
<div>

### AI Session

- **Context & Harness** — the basics
- **Pragmatic skills & commands**
  - `superpowers` — brainstorming · writing-skills
  - external — `code-reviewer` · `api-and-interface-design`
  - internal — `harness-deploy` · `dogfood` · `qa-explore`

</div>
</div>

---

# Oblivionis — design rationales

<div class="grid grid-cols-12 gap-8 pt-2 text-sm leading-relaxed">
<div class="col-span-5">

**出發點與定位**

<v-clicks>

- So-called: 'mini portal'
- 出發點1：測試 **agent development** 的極限
- so far **zero manual coding**
- 重來過不只一次——AD methodology 還不成熟、模型一直在進步、架構也推倒重來
- 另一個出發點2：意圖打造 **agent-friendly** 的開發環境——portal 目前的技術債與技術堆疊都混亂不堪
- 但不會發生「取代 portal」這件事——目前是並行存在，性質上還算個人 side project
- 目前具備 portal 約 **60%** 的功能
- UI 刻意選擇不同的樣式，甚至 UX flow 也在功能不變的情況下試圖重新設計

</v-clicks>

</div>
<div class="col-span-7">

**架構與技術選擇**

<v-clicks>

- 新的架構：把所有可以獨立運作的部分，依照責任跟分層做抽象後從 mini portal 切割出去
    - 盡可能地打薄 application
    - migration 或建立新的 app 都更方便
- ALL TypeScript
    - Actually I hate TypeScript. I don't think it really helps - if the reader/writer is human being.
    - And in the past, transforming works into TypeScript is heavily time-consuming task.
    - But for Agent harness this is **ACCEPTABLE** even only increase 5%.
    - Also this help to drops the necessity of `core/device`
- Basically follow *Functional Core, Imperative Shell* pattern
    - That is to say, many compositions over basic javascript modules/functions.
    - The whole package swarm is still pure TypeScript/JavaScript.

</v-clicks>

</div>
</div>

---
layout: center
---

# The whole board

<div class="text-center">

<Excalidraw drawFilePath="./package-map.excalidraw" :darkMode="false" class="mx-auto max-h-[78%]" />

</div>

---

# Oblivionis — assembled from shared planks

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**Everything common is already extracted**

- **API Client** — replaces `ApiServiceInterface`
- **Components** — shadcn-based
- **Authentication** — via the API client
- **Permission**
- **Domain modelling** — incl. device
- **Streaming** — the new typed stack

</div>
<div>

**Target / plan**

<v-clicks>

- **AI-first / API-first**, with a real **harness**
- **Agent self-care** — the app is legible enough for agents to maintain
- A **feature PoC** site
- A **non-feature improvement PoC** site (perf, a11y, DX)

</v-clicks>

</div>
</div>

---
layout: section
---

# API Client SDK

## The repository-pattern swarm — `api-client` · `auth` · `permission`

---

# One stack, many consumers

## The same API client drives a **web portal** and a **terminal client**

<div class="grid grid-cols-2 gap-4 pt-2">
<div>

<img src="/oblivionis-web-devices.png" class="rounded shadow border border-gray-200" alt="Oblivionis web devices list" />

<div class="text-center text-xs pt-1 opacity-70">
<b>Oblivionis</b> — shadcn-vue web UI · <code>48 devices</code>
</div>

</div>
<div>

<img src="/oblivionis-tui-devices.png" class="rounded shadow border border-gray-200" alt="Terminal client devices list" />

<div class="text-center text-xs pt-1 opacity-70">
<b>TUI client</b> — same orgs · sites · devices, in the terminal
</div>

</div>
</div>

<div class="pt-3 text-center text-sm" v-click>
Different shells, <b>one data plane</b> — <code>api-client</code> · <code>auth</code> · <code>domain</code>.
The proof that these layers are <b>independently reusable</b>, not portal-only plumbing.
</div>

---

# `lib-vsaas-api-client`

## A semi-autonomous client, bound to the API schema, via repositories

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

```ts
// domain-oriented, transport-hidden
apiClient.gql.devices.list()
apiClient.rest.organizations.create({ /* … */ })
```

- **Repository pattern** — `interfaces` ＋ `implementations` ＋ `mocks`
- One surface over many backends —
  `backend · graphql · openapi · vortexai · iot · dm · reseller · vpp`
- **Adapters** hide transport — `GraphQLAdapter` / `RestAdapter`
- The expected **replacement for `ApiServiceInterface`** in portal
- Configured **on the consumer side**

</div>
<div>

**Why build this at all?**

<v-clicks>

- 本質上是 **APIServiceInterface** 的大幅重構版本，建立在真實 API（RESTful / GraphQL）之上
- 意圖是淡化 **API schema** 層的影響——把 portal 的全部功能，以某種 `domain` 為中心，拆解成易理解的 API
- 未來是平台化的世界；-VSAAS 會不會走到那一步我不知道-，但這個 **API SDK** 可以是 **Agent MCP** 的起點
  <div class="text-sm opacity-70 pl-4">（讓 Agent 直接讀 API schema 去猜怎麼呼叫，並不友善）</div>
- 不負責任何資料儲存行為
- 暫時將 MOCK 也放在這裡管理，而非透過 msw
- 理論上也可以用來做完整的 API Test
- 可以串接任何能接受 JavaScript 的 UI consumer

</v-clicks>

</div>
</div>

<div class="pt-3 text-xs opacity-70" v-click>
<b>TODO</b> — an agent command/skill to <b>sync</b> the client to the schema · a <b>version-bump</b> mechanism
</div>

---

# `lib-vsaas-api-client` — what it covers

## Portal vs VSaaS-AI consumption · 41 repos · 228 methods

<div class="grid grid-cols-3 gap-4 pt-2 text-sm">

<div class="p-3 rounded bg-blue-50 dark:bg-blue-900/30" v-click>

**Portal-only · 26**

<div class="text-xs opacity-80 leading-relaxed pt-1">
device-group · site · user · role · permission · view · floor-plan · firmware · alarm · alarm-setting · webhook · notification · integration · access-control · sso · signaling · snooze-rule · sip · timelapse · api-key · audit-log · si · org-backend
</div>

</div>
<div class="p-3 rounded bg-violet-50 dark:bg-violet-900/30" v-click>

**Shared · both · 9**

<div class="text-xs opacity-80 leading-relaxed pt-1">
<b>Device</b> · <b>Organization</b> · <b>Archive</b> · <b>Recording</b> · <b>Event</b> · <b>Auth</b>
<div class="pt-1 opacity-70">(the device/org/playback basics every app needs)</div>
</div>

</div>
<div class="p-3 rounded bg-fuchsia-50 dark:bg-fuchsia-900/30" v-click>

**VSaaS-AI · 6** <span class="opacity-60">(vortexai · 31 methods)</span>

<div class="text-xs opacity-80 leading-relaxed pt-1">
<b>DeepSearch</b> · <b>ThinkSearch</b> · <b>CaseVault</b> · <b>FaceProfile</b> · <b>AsyncSearch</b> · <b>Feedback</b>
</div>

</div>

</div>

<div class="pt-3 text-xs opacity-60" v-click>
8 backends — `backend` · `graphql` · `openapi` · `vortexai` · `dm` … &nbsp;·&nbsp; `reseller` / `vpp` excluded (they belong to the reseller portal).
</div>

---

# `lib-vsaas-auth`

<div class="grid grid-cols-2 gap-6 pt-4 text-sm">
<div>

**What it replaces**

- The `Authentication` module in portal
- **`lib-aws-amplify`**

**What it is**

- A **full abstraction** over everything auth-related, with **pluggable providers**

</div>
<div>

**Design Rationale**

<v-clicks>

- 預想中 API Client 應該不需要知道 Authentication 如何建立的
- Consumer 要做 configure 並且注入給 API Client
- 目前背後 wire amplify(cognito)，等待日後替換成專用 Auth API
- TODO— MFA · SSO · WebAuthn · …

</v-clicks>

</div>
</div>

---

# `lib-vsaas-permission`

<div class="pt-6 text-sm max-w-2xl">

**Design Rationale**

- 本質為 portal permission 相關模組的獨立抽象層
- Handles **all permission work** for the consuming app
- Sits alongside `api-client` + `auth` as the third piece of the data-plane swarm
- 吸收實作細節，方便替換

<div class="pt-4" v-click>

> ⚠️ **Will need rework** when the backend migrates its authorization model
> from the current **`rbac`** to **ReBac** (relationship-based access control).

</div>

</div>

---

# `lib-vsaas-device-client`

## The MQTT control plane — intentionally **not** the API client

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**Design Rationale**

- 刻意從 API Client SDK 中分離出來，因為主要 protocol 是 MQTT
- 另一個刻意分離出去的 SDK: image based service(wiring aws S3)

</div>
<div>

**What it is**

- A typed, mockable **per-device control plane** —
  PTZ · speaker · relay · audio
- Same idiom as `api-client`: **adapter + repository + factory**
- **No** runtime dependency on `api-client`; ships **no** S3 SDK
  (byte transfer enters via an injected `StoragePort`)

</div>
</div>

---

# The S3 image SDK — every thumbnail

## `ThumbnailResolver` over `lib-vsaas-storage` (ADAT-282)

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**What it does**

- Resolves **every thumbnail** to a renderable object URL —
  device · view · case-vault cover · search-object
- `ThumbnailResolver` → `S3ObjectReader` reads an `S3ObjectRef { bucket, key }` from S3 *(in `device-client/media`)*
- S3 client surface from **`lib-vsaas-storage`** (`@aws-sdk/client-s3` + presigner)
- Reactive **`useResolvedThumbnail`** — aborts in-flight reads, revokes object URLs on unmount

</div>
<div>

**Why S3 + scoped creds**

<v-clicks>

- Thumbnails are **large binaries in S3**, not API payloads
- Two **time-limited credential scopes**:
  - `deviceTokens.grant()` → device-scoped · **push-storage** bucket (device + ThinkSearch object thumbnails)
  - `faceProfiles.grant()` → JWT/org-scoped · **face-profile** bucket
- Consumer **injects creds + transport** — the app edge stays AWS-SDK-light
- Even the **unauthenticated shared-case view** gets a resolver override

</v-clicks>

</div>
</div>

---

# Portal — the component system today

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**Four shared component libraries**

| library | comps | files | base |
|---|--:|--:|---|
| `advanced-vue-components` | 68 | **108** | Less · theme-color |
| `generic-vue-components` | 61 | 39 | Less · theme-color |
| `vsaas-vue-components` | 30 | 19 | Less · device/stream |
| `shadcn-vue-components` | 478 | 3 | Tailwind · design-tokens |

<div class="text-xs opacity-70 pt-1">
~159 "old" components on Less + theme-color · <code>advanced</code> also couples to <code>@vivotek/device</code> + streaming
</div>

<div class="pt-3" v-click>

**+ 508 of portal's own, never-extracted** <code>.vue</code>

<div class="text-xs leading-relaxed pt-1">
<b>pages/ 349</b> — device 99 · system 86 · floorplan 24 · view 22 · notification 17 · …<br/>
<b>components/ 151</b> — Dialogues 60 · reskin 17 · Filter 8 · … <span class="opacity-70">(+ layouts 6)</span>
</div>

</div>

</div>
<div>

**Two design systems + a reskin bridge**

<v-clicks>

- **Old** — Less + `@vivotek/theme-color` (v1) + `less-vsaas-common`
- **New** — Tailwind v3 + `@vivotek/design-tokens` (Design System v2)
- **Reskin shims** (22 files) — `theme-color-reskin` · `vsaas-tailwind-reskin-config` · `lib-svg-icon-reskin`
- Even **icons** are doubled — `lib-svg-icon` vs `lib-svg-icon-reskin`

</v-clicks>

<div class="pt-4 text-sm" v-click>
And <b>426 of 507 (84%)</b> of those in-app components carry a local <code>&lt;style&gt;</code> block — mostly <code>scoped</code>, ad-hoc, <b>not reused</b>.
</div>

</div>
</div>

---

# `shadcn-vue-components`

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**The stack**

- 無頭元件系統的首選 (Anthropic official frontend design skill reference)
- Built on **Reka UI** + **Tailwind**, **Storybook**-documented
- Currently **coupled to `design-tokens`** in the monorepo
  - *this coupling should be reworked later*

</div>
<div>

**Design principle — compose, don't inherit**

<v-clicks>

- A **semantic** component is assembled from **several tiny** components
- The consumer **picks the pieces it needs** and composes them
- shadcn = primitives **vendored into the repo** — own and edit them, don't fight an upstream library

</v-clicks>

</div>
</div>

<div v-click class="pt-3">

```vue
<script setup lang="ts">
import { Dialog, DialogTrigger, DialogContent, DialogHeader,
  DialogTitle, DialogDescription, DialogFooter, Button } from '@vivotek/shadcn-vue-components'
</script>

<template>
  <Dialog>                                   <!-- one semantic component… -->
    <DialogTrigger as-child><Button variant="outline">Delete device</Button></DialogTrigger>
    <DialogContent>                          <!-- …composed from tiny parts -->
      <DialogHeader>
        <DialogTitle>Delete this device?</DialogTitle>
        <DialogDescription>This action cannot be undone.</DialogDescription>
      </DialogHeader>
      <DialogFooter><Button variant="destructive">Confirm</Button></DialogFooter>
    </DialogContent>
  </Dialog>
</template>
```

</div>

---
---
# component management is a pain.

* 我應該不需要解釋為什麼？
* 不管是否採用 shadcn，以 Agent 為主的開發模式必須統一做法
    * 也不建議再從頭手刻任何基本元件
    * 提供自由度不代表要完全給予自由
* storybook
    * 以前沒有人力維護 -> 現在有 Agent
    * 拿來跟 UX 溝通用
    * 讓 UX 透過 Agent Skill 修改 Storybook 後前端再導入 portal 使用
    * 以上都是幻想，但不做就永遠停在這
* Storybook content
    * (tokens)/components/patterns/layouts/pages
    * ~100% consuming App coverage.
    * NO BUSINESS LOGIC!(?)
        * 反向例子：特別複雜的流程式 UI，請 UX 透過 Agent 產出 prototype，要不要放進 storybook 另說

---

# VSaaS Domain — the data layer

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**實驗中模組**

- 原始設計思路：把資料儲存相關邏輯從 UI Client 中提出
- 規格尚不穩定，實際上目前只承擔了 server side data cache（透過 vue-query）
- 最終想法是將 store 機制也內嵌，但不一定會發生

</div>
<div>

**Two layers, kept distinct**

<v-clicks>

- **`lib-vsaas-domain`** → **TanStack Vue Query** —
  queryKey factories, query composables, API-to-UI mappers
  *(Query is a peer dep; the consumer owns the `QueryClient`)*
- The **app** layers its own **Pinia** stores on top for local/UI state

</v-clicks>

</div>
</div>

<div class="pt-3 text-xs opacity-70" v-click>
Server-state caching (Query) and client-state (Pinia) are deliberately <b>different jobs</b> — not the same store.
</div>

---
layout: section
---

# Streaming

## "We all know streaming is a mess. Again and Again"

---

# Streaming — the rewrite

<div class="grid grid-cols-12 gap-6 pt-1">
<div class="col-span-5 text-sm">

*Design Rationale*

- Streaming 相關模組複雜性跟可維護性的困難度
- 實現性做法: 讓 Agent 徹底理解整條 streaming 路徑後以及規格後捨棄原架構重新以較為合理的新分層架構實作
- 目前仍然充滿不確定性
    - 捨棄 WASM 的可行 - WebGL Dewarp
    - 帶回 OffscreenCanvas
    - 複雜的 hls/webrtc 以及多裝置並行機制
    - vaom
- 不再依賴 `@core/device`

</div>
<div class="col-span-7">

<Excalidraw drawFilePath="./streaming-stack.excalidraw" :darkMode="false" class="max-h-[74%]" />

</div>
</div>

<div class="pt-1 text-xs opacity-75" v-click>
<b>Shipped on main:</b> <code>lib-stream-contracts</code> (typed contracts) · <code>lib-stream-core</code> · <code>lib-stream-vue</code> · <code>lib-device-plugin-odyssey</code> (P2P/WebRTC) · <code>lib-stream-conformance</code> (real + mock parity) · real-device demo (ADAT-429) — wrapping legacy <code>rtsp-player</code> / <code>webrtc-odyssey</code> / <code>hls-player</code> behind types.
</div>

---
layout: center
---

# Streaming — the new pipeline, end to end

<div class="text-center">

<Excalidraw drawFilePath="./streaming-flow.excalidraw" :darkMode="false" class="mx-auto max-h-[80%]" />

</div>

---

# `core/device` — the sunset


**All after all**

- 假設以上 migration 都順利發生(除了 UI component)
- device 本質上是...
- A **god-object** pattern that **also reaches into data storage** inside itself
- 全部 TypeScript 化之後就到了說再見的時候
- 原本設計了 core/device-v2 又 drop 了
    - 考量到 Agent Friendly，這始終不是一個 good pattern
- 所有功能會分散到：`lib-vsaas-api-client`, `lib-vsaas-device-client`, `lib-streaming-core`


---
layout: center
class: text-center
---

# Catch up

<div class="text-left max-w-2xl mx-auto pt-2 space-y-3 text-base">

<v-clicks>

- Every item above **deserves a strong promotion** of its own — IMO each is a real, reusable building block
- If you'd like to **take one from me** — please come talk to me
- Otherwise I'll **proceed slowly on my own**, or hand a specific piece to whoever wants it
- 讓子彈飛一會兒

</v-clicks>

</div>

<div class="pt-8 opacity-60 text-sm" v-click>
The whole point of the swarm shape: each package is independently ownable.
</div>

---
layout: section
---

# AI Session

## Context, harness, and the skills I actually use

---

# Context & Harness — the basics

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**Context**

- The agent is only as good as **what's in its window**
- The architecture **is** the context: clean seams, typed contracts, mocks, specs — these are what an agent reads to work safely
- "Our architecture is the prompt."

</div>
<div>

**Harness**

<v-clicks>

- A **repeatable scaffold** around the agent: how it builds, deploys, verifies
- Oblivionis has a real one — `pnpm deploy:preview` → a per-branch **Amplify preview URL**
- The agent (or a human) **reads the URL back** and verifies against a real deploy

</v-clicks>

</div>
</div>

---

# Pragmatic skills & commands

<div class="grid grid-cols-3 gap-4 pt-4 text-sm">
<div class="p-3 rounded bg-blue-50 dark:bg-blue-900/30" v-click>

**`superpowers`**

- `brainstorming` — idea → design before any code
- `writing-skills` — author new skills

</div>
<div class="p-3 rounded bg-sky-50 dark:bg-sky-900/30" v-click>

**external**

- `code-reviewer`
- `api-and-interface-design`

</div>
<div class="p-3 rounded bg-emerald-50 dark:bg-emerald-900/30" v-click>

**internal**

- `harness-deploy`
- `dogfood`
- `qa-explore`

</div>
</div>

<div class="pt-6 text-center text-xs opacity-70" v-click>
The internal ones live <b>under Oblivionis</b> today — portable back to portal, or extractable as a standalone package later.
</div>

---

# `superpowers` — brainstorming & writing-skills

<div class="grid grid-cols-2 gap-6 pt-2 text-sm">
<div>

**`brainstorming`**

- 目前綜合能力最強的技能框架起手式，後續有十個連續技能
- 給 junior/senior 的建議：認真思考腦力風暴時 Agent 提出的選項而非無腦選擇 recommended
- 基本上被我用在任何行動的起始點，除非該行動需要脫手

</div>
<div>

**`writing-skills`**

<v-clicks>

- 用 TDD 幫你寫 Agent Skill
- 後面投影片分享的內部技能都是用 `writing-skills` 寫的

</v-clicks>

</div>
</div>

---
---

# google agent-skills
* code-reviewer
    * 利申：本人 code review 經驗= 數千個 PR; 審核過數十萬行程式碼; 手寫過十多萬行以上 review comments
    * 此技能 code review 精度跟廣度已經超越我能做到的程度（除非一開始就歪掉），而且速度驚人
    * 身為 junior：學習理解該技能提出的需要調整面向，判斷是否需要修改
    * 身為 senior：理解該技能背後運作原理（基於某些 coding principle 做出的建議）
* api-and-interface-review
    * API 從來不只是前後端
    * 模組與模組之間也有 Interface
    * 當有模組間溝通設計必要時，使用此技能審核

---

# Internal skills — built on Oblivionis

<div class="space-y-3 pt-2 text-sm">

<div v-click class="p-3 rounded bg-emerald-50 dark:bg-emerald-900/30">

**`harness-deploy`** — one command from working copy → a live, per-branch preview URL. Closes the loop so an agent can *see* its own change deployed.
    - for poral: deploy to `harness-xxx.harness.dev.vortexcloud.com`
    - for obvilious: deploy tp `ob-xxx.harness.dev.vortexcloud.com`

** Remeber to delete outdated deploy via `harness-delete`

</div>

<div v-click class="p-3 rounded bg-emerald-50 dark:bg-emerald-900/30">

**`dogfood`** — drive the app the way a user would, on our own stack, to surface what only shows up in real use.

</div>

<div v-click class="p-3 rounded bg-emerald-50 dark:bg-emerald-900/30">

**`qa-explore`** — agent-driven exploratory QA across the app, finding the gaps a fixed test suite won't.

</div>

</div>


---
---
# Workflow via Skills

1. openspec or superpowers
2. code-reviewer (and api-and-interface-review)
3. local UAT
4. harness-deploy + remote UAT
5. after 3+4: create PR

---
layout: end
---

# Thank you

<div class="opacity-70 text-sm pt-4">
WebDev Talk · 2026 mid-year · VSaaS Web Technology
</div>
