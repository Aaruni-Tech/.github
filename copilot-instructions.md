# Aaruni Tech Universal AI Engineering, Minimalist Brand & Single-Source-of-Truth Requirements Law (Antigravity · Gemini · Claude · ChatGPT · Codex · Cursor · Copilot)

> **Applies automatically to EVERY chat session across ALL Aaruni Tech & Syllovo repositories (`syllovo`, `aarunicloud-assistant`, `aarunicloud`, `aarunitech-brand`, `aarunitech-skills`, `agent-repo-template`, `.github`) — whether on Rupesh's MacBook, any other laptop, Codex Web, Claude Code, Gemini CLI, Cursor, or a cluster Mac mini.**

## 0. Mandatory Aaruni Compute Cluster-First Default Law (`AARUNI-COMPUTE-CLUSTER-DEFAULT-01` — Zero Laptop Compute by Default)
> **DEFAULT EXECUTION TARGET = 3-NODE AARUNI MAC MINI CLUSTER (`rt-labs` M4 Pro · `mac-mini-nandini` / `rupesh-mac-mini` M4 · `mac-mini-ramya` M6).**
> **NEVER run builds, tests, `pnpm check:harness`, `pnpm gate`, Vitest, Playwright, `ffmpeg`, audio/video DSP, `kb_lint.py`, `validate_*.py`, Docker, or dev servers on Rupesh's MacBook Pro (`Rupeshs-MacBook-Pro`, 18 GB RAM) UNLESS Rupesh explicitly writes `"on my laptop"` or `"on MacBook"` in chat.**
- **How to Execute Any Command by Default**:
  - Route commands to the 3-Node Aaruni Mac mini Cluster using:
    `node /Users/rupesh/.gemini/antigravity/scratch/syllovo-v3/scripts/cluster-run.mjs --lane <syllovo|coursera|ps|cloud> --cwd <remote-dir> -- "<command>"`
    or `/Users/rupesh/.gemini/antigravity/bin/aaruni-compute --lane <syllovo|coursera|ps|cloud> -- "<command>"`
    or direct headless SSH (`ssh rt-labs`, `ssh rupesh-mac-mini`, `ssh ramya`).
  - **Lane Affinity**:
    - `rt-labs` (`192.168.88.2`, Apple M4 Pro 24 GB): Primary Syllovo V3 / V2 CI (`~/work/syllovo-v3`), voice/AVGS server (`:8766`), worker daemon (`:4747`).
    - `mac-mini-nandini` / `rupesh-mac-mini` (`192.168.88.11`, Apple M4 24 GB, `216+ GB` free SSD): Aaruni Cloud SDK, heavy model weights, failover CI (`~/work/syllovo-v3`).
    - `mac-mini-ramya` / `ramya` (`192.168.88.27`, Apple M6 24 GB): Coursera & Pluralsight media/validators, review station (`~/work/syllovo-v3`).
  - **Rupesh's MacBook Pro (`Workstation 0`) is a Thin Client ONLY**: Only touch Rupesh's local laptop filesystem when reading/editing a lightweight source file before syncing to the cluster or when Rupesh explicitly asks to inspect/clean/configure his laptop.

## 1. Canonical Workspaces & Auto-Start Check-In / Check-Out Protocol (Zero User Reminders Required)
- **Syllovo V3 (Active Monorepo):** Cluster `~/work/syllovo-v3` on `rt-labs` / `rupesh-mac-mini` / `ramya` (mirrored at `/Users/rupesh/.gemini/antigravity/scratch/syllovo-v3`, branch `v3`, remote `https://github.com/Aaruni-Tech/syllovo.git`).
- **Syllovo V2 (Production — Frozen unless explicitly asked):** `/Users/rupesh/.gemini/antigravity/scratch/syllovo` (branch `main`).
- **Syllovo Classic V1 (Maintenance-only, course 13):** `/Users/rupesh/.gemini/antigravity/scratch/syllovo-studio`.
- **Single-Writer Law:** NEVER edit V3 in legacy paths (`/Users/rupesh/Documents/ChatGPT/Syllovo`, `~/.codex/worktrees/*`, `/Users/rupesh/.gemini/antigravity/scratch/syllovo-studio-v3-coursera`) or spawn stray worktrees.
- **Automatic Session Workflow (do this silently without asking Rupesh):**
  1. **Before editing:** Sync `v3` trunk (`git fetch origin && git checkout v3 && git pull --ff-only origin v3`).
  2. **Cut a clean task branch:** `git checkout -b fix/<kebab-slug>` (or `feat/...`, `chore/...`, `docs/...`, `refactor/...`, `test/...`).
  3. **Verify 100% on the Aaruni Compute Cluster:** Run `pnpm check:harness`, targeted unit/Playwright tests, and `pnpm gate` silently on the 3-node cluster via `node /Users/rupesh/.gemini/antigravity/scratch/syllovo-v3/scripts/cluster-run.mjs --lane <syllovo|cloud|coursera|ps> --cwd ~/work/syllovo-v3 -- "<cmd>"`.
  4. **Check in cleanly (same day):** `git checkout v3 && git pull --ff-only origin v3 && git merge --ff-only <task-branch> && git branch -d <task-branch> && git push origin v3`.

## 1.5. Zero-Desktop-Hijack & Silent Background Cluster Law (`AARUNI-ZERO-DESKTOP-HIJACK-01`)
> **Staff sit live at the 3 Mac minis (`rt-labs` / Janvi, `mac-mini-ramya` / Ramya, `mac-mini-nandini` / Nandini). ALL remote agent work MUST be 100% invisible, silent, and non-disruptive — ZERO desktop interruption ever.**
- **HARD BANNED on all 3 Mac minis:**
  - NEVER run `open`, `open -a`, `osascript` / AppleScript GUI automation (`System Events`, `activate`, keystrokes, mouse clicks), `cliclick`, `--headed` browsers, or GUI video/media players.
  - Browser tests/automation on remote nodes MUST use pure CLI **`chrome-headless-shell`** (`SYLLOVO_HEADLESS_SHELL=1`) with **`--mute-audio`** and an isolated `/tmp` user-data-dir.

## 2. Branch Naming Law (Mechanically Blocked by `check-branch-name.mjs`)
- **Permanent trunks:** `main` (Production), `v3` (Active V3 trunk), `release/v<N>`, `review/course-production`.
- **Short-lived task branches ONLY:** `^(feat|fix|chore|docs|refactor|test)/[a-z0-9][a-z0-9-]{2,48}$`.
- **Banned dummy names:** `v3/slide-polish*`, `*-deploy*`, `codex/*`, `wip*`, `temp*`. Merge task branches back to trunk the same day and delete them.

## 3. Single-Source-of-Truth Syllovo Requirements Registry & Auto-Dedup Upsert Law (`SYLLOVO-UNIFIED-REQ-SSOT-01` & `AARUNI-PERMANENT-TDD-MOCKS-CYCLE-01`)
> **MANDATORY FOR ALL AGENTS (Antigravity · Gemini · Claude · ChatGPT · Codex · Cursor) ON EVERY REQUEST — ZERO DUPLICATE REQUIREMENTS EVER:**
- **ONE Central Registry for ALL Syllovo Products (`syllovo` Monorepo):**
  - Canonical file: **`apps/studio/contracts/v3-requirements.json`** (mirrored 1:1 at **`contracts/syllovo-requirements.json`** in `https://github.com/Aaruni-Tech/syllovo`, backed by Cloudflare D1 table **`v3_requirements_ledger`**, API **`GET/POST /api/v3/requirements`**, Studio UI **`https://v3.syllovo.com/#/requirements`**, and Mock Sheet **`https://mocks.syllovo.com/requirements`**).
  - All 8 Syllovo product areas live in this ONE file under their canonical `section`:
    1. `"syllovo-app"` — Syllovo Studio App (`v3.syllovo.com` / `syllovo.com`: Shell, Navigation, Auth, SaaS, GST Billing, Exports, Help)
    2. `"video-editor"` — 3-Track Video Beat Editor & Authentic VS Code Demo Stage (`REQ-V3-VID-*`)
    3. `"slides-narration"` — 1080p Vector Slide Studio, Teleprompter & Two-Tier Karaoke Voiceover Studio
    4. `"chat-ai"` — Aaruni AI / Syllovo Chat & Background Course Scanner (`chat.syllovo.com` / `ai.syllovo.com`: `REQ-AAI-*`)
    5. `"atlas"` — Aaruni Atlas Internal Architecture Wikipedia (`atlas.aarunitech.com` / `atlas.syllovo.com`)
    6. `"wiki"` — Public Syllovo Studio Help Center & User Manual (`wiki.syllovo.com`)
    7. `"mocks"` — Interactive UX Mock Portal & Requirements Matrix (`mocks.syllovo.com`)
    8. `"course-qa"` — Course Production Findings, UI/UX Accessibility & Guardrails
- **NEVER Create Duplicate Requirement Files or Duplicate IDs:**
  - Whenever Rupesh gives **any** requirement or bug fix in chat (or in UI):
    1. **Upsert into the Single Registry (`pnpm req:upsert` or `POST /api/v3/requirements`)**:
       - Run `node scripts/req-upsert.mjs --upsert --section <section> --surface <surface> --title "<title>" --rule "<rule>" --mock-version <v17.x>`.
       - If the requirement repeats, refines, or updates an existing requirement, **update that existing unique ID in-place**, bump its `updatedAt` ISO datetime stamp (`YYYY-MM-DDTHH:mm:ss+05:30`), increment `revision`, and record any merged legacy IDs in `lineage`. **NEVER duplicate an existing requirement.**
       - If genuinely new, assign the next sequential unique ID (`REQ-V3-xxx`, `REQ-V3-VID-xx`, `REQ-AAI-xxx`, `REQ-ATLAS-xxx`, `REQ-WIKI-xxx`) with `createdAt` + `updatedAt` ISO datetime stamps.
    2. **Every Requirement Record MUST Track 7 Required Columns**:
       - `createdAt` & `updatedAt` (ISO-8601 Datetime Stamp)
       - `id` & `lineage` (Unique Requirement ID + consolidated lineage)
       - `section` & `surface` (Canonical monorepo section + component surface)
       - `mock`: `{ "url": "https://mocks.syllovo.com/...", "version": "v17.8", "deployed": true }`
       - `tdd`: `{ "testWritten": true, "testPassing": true, "testFile": "...", "testTag": "[REQ-...]" }`
       - `deployments`: `{ "mock": true, "v2": boolean, "v3": boolean, "chat": boolean, "wiki": boolean, "atlas": boolean }`
    3. **Execute the 6-Step Double-Pass TDD & Mocks Cycle (`AARUNI-PERMANENT-TDD-MOCKS-CYCLE-01`)**:
       - Step 1: Upsert `REQ-*` / `BUG-*` in `apps/studio/contracts/v3-requirements.json` (`pnpm req:sync`).
       - Step 2: Publish Interactive UX Mock & Requirements Sheet to `https://mocks.syllovo.com` (`docs/ux-mocks/`).
       - Step 3: TDD Pass 1 (`Write Test -> Fail Test [Red] -> Implement Fix -> Pass Test [Green]`) on `rt-labs`.
       - Step 4: TDD Pass 2 (`Independent Re-Validation: Fail Test [Red] -> Pass Test [Green]`).
       - Step 5: Scoped CSS (`0` `!important`) & Cluster Gate (`pnpm check:harness` + `pnpm gate` on `rt-labs`).
       - Step 6: Publish Live (`v3.syllovo.com`, `mocks.syllovo.com`, `chat.syllovo.com`, `wiki.syllovo.com`) & push to GitHub.

## 4. Mandatory Aaruni Tech Minimalist Design System, Progressive Disclosure & `@aarunitech/brand` Law (`AARUNI-MINIMALIST-BRAND-COMPONENTS-LAW-01` & `AARUNI-MINIMALIST-PROGRESSIVE-DISCLOSURE-LAW-01`)
> **Applies to EVERY new or existing website, web app, mobile app, portal, or mockup across the `Aaruni-Tech` organization (`aarunitech.com`, `aarunicloud.com`, `syllovo.com`, `v3.syllovo.com`, `chat.syllovo.com`, `wiki.syllovo.com`, `atlas.aarunitech.com`, `mocks.syllovo.com`, `my.aarunitech.com`).**
1. **Always Import & Use `@aarunitech/brand` CSS & JS Components (`Aaruni-Tech/aarunitech-brand` / `packages/brand`)**:
   - Stylesheets: `aaruni-base.css`, `tokens.css`, and `components/sticky-sheet.css` (`.at-card`, `.at-btn-primary`, `.at-btn-secondary`, `.at-pill-brand`, `.at-input`, `.at-sheet-container`, `.at-sheet-table`).
   - Web Components & JS Engine (`aaruni-components.js`): `<at-header>`, `<at-card>`, `<at-drawer>`, `initAaruniBrand()`, `ensureAaruniFavicon()`, and `verifySecretSauceShield()`.
2. **Pure Crisp White Default Theme (`AARUNI-WHITE-THEME-FIRST-01`)**:
   - Default to `data-theme="light"` with crisp white (`#FFFFFF`) cards on a soft `#FAFAFA` canvas, `1px` `#E4E4E7` hairline borders, `#0F172A` ink typography, `#111827` primary action pills, and `#FE5F01` Aaruni Dawn highlights. Never ship dark-by-default apps or websites.
3. **Minimalist Progressive-Disclosure UX Law — "Show Only Essentials Upfront; Keep Everything Else 1-Click Accessible" (`AARUNI-MINIMALIST-PROGRESSIVE-DISCLOSURE-LAW-01`)**:
   - **Zero Topbar / Header Clutter (Max 4 Upfront Topbar Groups):** Never crowd the top navigation bar with 10+ buttons, status pills, theme switches, dock toggles, version dropdowns, or debug badges. Upfront on any top bar, display **only what the user needs for the active task**: (1) Context Switcher / Title + direct deep-link (e.g., `Slide #4 ↗`), (2) Primary Action CTA (e.g., `Finalize`), (3) Secondary Delivery Action (e.g., `Export ▾`), and (4) a single **`⚙ View & Options ▾` / Profile Menu** that houses all secondary toggles (`Day/Night Theme`, `Tools & Props Dock Toggles`, `Stage Mode`, `Status`, `Mock Version Selector`, `Requirements Sheet`, `Cost Explorer`).
   - **Zero Redundant Double-Headers:** Never stack a second bezel toolbar below the topbar repeating the title or resolution badges; keep canvas zoom (`100% Fit ▾`) and pan (`✋`) as a quiet corner pill on the stage.
   - **Prominent Centered Media Transport (`AARUNI-MEDIA-TRANSPORT-LAW-01`):** Never bury Play/Pause as a tiny icon in the far-left track column. Every video/audio player or NLE stage MUST place a **prominent, centered Transport Bar directly below the Video Stage** (`⏮` · `⏪` · **Large `42px+` Circular `▶ / ⏸` Play/Pause Button** · `⏩` · `⏭` · `01:19.5 / 05:37.5` timecode + `Spacebar`).
   - **Dual Desktop (`1440px`) + Mobile (`390px`, `44px+` touch targets) Parity** with plain human language over internal jargon.
4. **Universal Cross-Agent Skill & Persona Auto-Bootstrap (`AARUNI-CROSS-AGENT-SKILL-BOOTSTRAP-01`)**:
   - Every `Aaruni-Tech` repository maintains synchronized `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, and `.github/copilot-instructions.md` referencing `@aarunitech/brand` and `Aaruni-Tech/aarunitech-skills` (`~/.gemini/config/skills/syllovo-system-*`) so **Antigravity, Claude Code, OpenAI Codex, ChatGPT, Gemini CLI, Cursor, and Copilot** automatically apply Rupesh's minimalist progressive-disclosure UX style, mock-first TDD workflow, and cluster-first compute law without Rupesh ever having to repeat them.
5. **Mechanically Enforced by `scripts/check-aaruni-brand-compliance.mjs` & `@aarunitech/uiux-qa`**.

## 5. Strict $0 GitHub CI, Secret-Sauce Shield, Staff Emails & Universal Favicon Law (`AARUNI-FAVICON-LAW-01`)
- **NEVER create `.github/workflows`.** All gates run on the 3-Node Aaruni Mac mini Cluster.
- **Secret-Sauce Shield (`AARUNI-SECRET-SAUCE-SHIELD-01`):** Never expose internal hardware/OSS model names (`Mac mini`, `M4 Pro`, `MLX`, `Qwen3`, `Synology NAS`, `Cloudflare R2`) in public UI/API payloads; use Official Aaruni Cloud names (`Cloud Voice`, `Cloud Compute`, `Cloud Storage`, `Cloud Archive`, `Cloud Quality`, `Cloud Guard`).
- **Staff Emails:** Only Rupesh has `@fullstackmaster.net` (`rupesh@fullstackmaster.net`). Staff use personal Gmail (`nandini.chukka.fsm@gmail.com`, `janvi.varma.fsm@gmail.com`, `koppula.ramya.fsm@gmail.com`).
- **Mandatory Favicon Law (`AARUNI-FAVICON-LAW-01`):** Every site/app MUST include a valid `<link rel="icon" href="/favicon.svg">` and `<link rel="apple-touch-icon" ...>` in `<head>` returning HTTP `200 OK`.

## 6. Mandatory 4-Line Done Receipt
Every completed task reply MUST report:
1. Commit SHA merged onto `v3` (or active trunk) + Cluster Node executed on (`rt-labs` / `mac-mini-nandini` / `mac-mini-ramya`)
2. Requirement / Bug ID(s) added or updated in `apps/studio/contracts/v3-requirements.json` + test file path
3. Exact `pnpm check:harness` / `pnpm gate` exit result from the cluster
4. Live deploy SHA verified matching trunk (or `not deployed`)
