# Regen V2 → Regen OS: Audit Findings and Execution Plan

Repo: `nrbns/Regen-V2` @ `09b1836` (main)
Constraints set by user: **2 builders (nrbns + Trinath)** · **ship Windows + macOS + Linux** · **runtime decided by a 2-week spike**

---

## 1. Context

nrbns wrote a blueprint (Regen OS: Browser → Intelligence → Agents → Memory → Redix → Ecosystem). It says "audit before coding" and "build 10 capabilities at 99%, not 100 at 60%". This plan is that audit plus a sequenced plan that fits a 2-person team.

**Headline finding:** Regen V2 is already the "100 features at 60%" problem the blueprint warns about. It has ~270k LOC (`src/` 170k, `server/` 49k, Rust 4.5k), 15+ backend entry points, ~7 tab-state implementations, and many mock/placeholder paths presented as working features. The real working core is small:
- per-tab native webviews
- profiles
- bookmarks
- the research/search pipeline
- the UI shell and avatar UI

The first job is to **shrink and harden**, not to add layers.

---

## 2. Audit scorecard (blueprint section → reality)

Status key: REAL = works · PARTIAL = works in part · MOCK = fake data/stubs · MISSING = not built

| Blueprint area | Status | Evidence (key paths) |
|---|---|---|
| **A. Browser foundation** | PARTIAL | **Real:** per-tab WebView2 child webviews (`src-tauri/src/browser_webview.rs`), per-profile data dirs + incognito for private, duplicate tab, bookmarks (localStorage), tab persistence. **Partial:** back/fwd via `eval("history.back()")`; history is in-memory per tab, and `routes/History.tsx` shows `MOCK_HISTORY`; downloads are explicit-only, and `routes/Downloads.tsx` shows `MOCK_DOWNLOADS`. **Missing:** stop, pin/reorder/group in live shell, multi-window, workspaces (dead stores), crash recovery (Rust `restore_session` never called), site permissions, search providers (Google hardcoded), reader mode, page-initiated downloads. Hard cap `MAX_TABS = 12` (`src/hooks/useShellBrowser.ts:24`). Rust SQLite history/bookmarks/sessions exist but the UI never writes them. |
| **B. Intelligence engine** | PARTIAL / heuristic | Intent = regex (`src/lib/command/IntentRouter.ts`). "Sentinel/Regen Core" (`src/core/regen-core/*`) is rules + animation. Model routing has 6+ overlapping paths (`src/core/llm/adapter.ts`, `src/core/ai/engine.ts`, `src/services/LLMRouter.ts`, `src/backend/ai/AIController.ts` [Tauri-1 API, always unavailable], `server/services/agent/llm.js`, `server/ai-bridge` [defaults to mock]). Ollama `phi3:mini` is the de-facto default. |
| **C. Agent system** | MOCK / theatre | `server/execution/ExecutionEngine.cjs` (the one `npm run dev` runs): only "Search" is real; "Reason"/"Respond" are `delay(350)`. Browser automation API returns fake success. DOM primitives act on the *Regen UI document*, not tabs. Booking/PPT/mail agents are mocks. ToolGuard consent has no UI listener → consent-gated tools time out after 30s. **No agent can act on a web page today.** |
| **D. Memory** | PARTIAL | IndexedDB SuperMemory is real (`src/core/supermemory/db.ts`). Embeddings fall back to hashed bag-of-words when the Python API is down. `services/rag` uses random vectors. `core/memoryPrivacy.ts` sets `encrypted = true` but encrypts nothing. No UI to inspect, delete or export memory. |
| **E. Redix** | NAMING ONLY | "Redix" = the 5,179-line Fastify server (`server/redix-server.js`). Tab suspension calls IPC channels with no handler; `optimizer.ts:97` `suspendTab()` calls `wake()`; memory monitor is a no-op; Python metrics are `random.uniform`. |
| **F. Voice/avatar** | UI REAL, voice MOCK | Avatar is real UI/state. `webkitSpeechRecognition` is likely unavailable in WebView2; `services/voice` uses `mockTranscribe`; Whisper CLI path writes to `/tmp/` (breaks on Windows). |
| **G. Research studio** | REAL (best asset) | `server/services/research/*`: multi-source search (Brave/Bing/CSE/Reddit/arXiv), rerank, LLM answer, OpenAI vector store. |
| **H. Connect/SDK/MCP** | MISSING | No MCP anywhere. `packages/skills-sdk` isn't imported. Extension registry is a hardcoded list. |
| **I. Cloud/sync** | PARTIAL code, likely unmounted | Sync routes are loaded with `require()` inside an ESM file (`server/package.json` `"type":"module"`, `redix-server.js:1810+`) and probably fail silently. Needs runtime verification. |
| **J. Security** | **FAILING** (blocks any public release) | See §3. |
| **K/L. Enterprise/infra** | MISSING | Correctly deferred. |

### Engineering health
- **CI is red by construction:**
  - ESLint config references the `react-hooks` plugin, which isn't installed.
  - Workflows call a missing `npm run tauri`, missing spec files, retired `ubuntu-20.04`, and `upload-artifact@v3`.
  - `test.yml`/`ci.yml` mask failures with `|| echo` / `|| true`.
- **Tests:**
  - `vitest.config.ts` excludes `tests/**` (~230 cases never run).
  - Stub aliases point to missing files.
  - `jest` isn't installed.
- **Type-checking skips much of the code:**
  - renderer tsconfig excludes `src/ui`, `src/modes`, `src/services`
  - 16 `@ts-nocheck` files
  - ~1,255 `any`
  - server JS not type-checked
- **Broken scripts and builds:**
  - 25 of 75 checked npm scripts point to missing files.
  - `apps/api` can't import `llm_assistant` (the file is `llm-assistant.py`).
  - `Dockerfile.server` is invalid.
  - `vite.config.redix.ts` input is missing.
- **Release:**
  - Updater is off with a placeholder pubkey; no code signing.
  - Version is 1.0.0 in package.json, "v0.1.0-demo" in commits, and 0.3.0 in the CHANGELOG.
  - Possible release-build blocker: `open_devtools()` without the `devtools` cargo feature.
  - Linux compile error: `_folder_path` in `commands.rs`.
- **Docs overclaim:** `REALTIME_GUARANTEES.md` (<1ms/<10ms, untested), CHANGELOG ("security hardening with sandboxing", "visual regression"), `backend-server.ts` ("owns browser state", but it's a log-only stub).

---

## 3. Security problems that must be fixed before anyone else runs it

1. **Open AI proxy on the LAN:**
   - `redix-server.js` binds `0.0.0.0`, has auth on 2 of 155 routes (anonymous allowed), and allows any CORS origin.
   - `/api/proxy/openai|anthropic` and `/api/ai/task` are unauthenticated, so anyone on the network can spend the keys.
   - The same open-CORS pattern is in `apps/api/main.py:96` (`*` + credentials) and `server/redix-core.ts:200`.
2. **Provider keys bundled into the client:** `VITE_OPENAI_API_KEY`, `VITE_ANTHROPIC_API_KEY`, `VITE_MISTRAL_API_KEY`, HF, Bing and others are inlined into JS. Mistral/HF are called directly from the renderer (`src/core/llm/adapter.ts:281`).
3. **Fake crypto:** `src/utils/secureStorage.ts` (XOR + hardcoded key), `src/lib/browser/passwordVaultStore.ts` (XOR with padded passphrase), `core/memoryPrivacy.ts` (flag only).
4. **Shell isolation:**
   - `tauri.conf.json` has `"csp": null` + `withGlobalTauri: true`; capabilities use `windows:["*"], webviews:["*"]`.
   - Iframe sandbox combines `allow-same-origin` + `allow-scripts` (`src/config/security.ts:28`).
   - `dangerouslySetInnerHTML` renders scraped HTML (`ArticleView.tsx:200`, `UniversalSearchUI.tsx:199`, `OfflineDocuments.tsx:63`).
   - `new Function(script)()` (`src/utils/stagehand-api.ts:211`).
5. **Unsafe IPC file paths:**
   - Download filenames from IPC are joined to the folder without sanitizing (path traversal).
   - `downloads:openFile` runs `cmd /C start "" <path>` on an unchecked path.
6. **Hidden failures:** `redix-server.js` overrides `console.error` and `uncaughtException`, so failures are swallowed.

---

## 4. Key decisions and trade-offs

### D1. Runtime: 2-week spike, with a pre-registered decision rule
The React UI is runtime-agnostic. Only the browser host (~4.5k LOC Rust, of which `browser_webview.rs` is the valuable 705 lines) is at stake.

| Criterion (weight) | Tauri 2 (WebView2 / WKWebView / WebKitGTK) | Electron (Chromium everywhere) |
|---|---|---|
| Agent can click/type/read DOM in tabs on all 3 OSes (30%) | Windows only via WebView2 CDP; WKWebView/WebKitGTK lack equivalent → per-OS code | `webContents.debugger` (CDP) identical on all OSes |
| Downloads, permissions, popups, find-in-page, stop (20%) | WebView2 COM events on Windows only; little on mac/Linux | First-class APIs (`will-download`, `setPermissionRequestHandler`, `setWindowOpenHandler`) |
| Rendering consistency across OSes (15%) | 3 different engines → 3× QA | One engine |
| RAM/footprint (15%) | Better | Worse (~+100–150 MB base) |
| Chrome extensions (10%) | None | Partial (`session.loadExtension`, MV3 limited) |
| Reuse of existing work (10%) | Keeps Rust host | Rewrites host in TS (~2–3 weeks) |

**Expected outcome given "Win+Mac+Linux with 2 people": Electron.** Tauri's advantages are Windows-only and its costs multiply per OS. The spike exists to confirm this with measurements, not opinion.

**Spike tasks (identical on both runtimes, Windows + macOS):**
1. 10 tabs with nav, stop, back/forward state events
2. page-initiated download with progress
3. camera/geo permission prompt
4. agent reads DOM + clicks a button + fills an input in a tab
5. kill -9 and restore session

Record idle and 10-tab RAM. Decide on day 10.

### D2. Backend: collapse 15+ servers into ONE local core service
A local-first desktop app does not need Fastify + FastAPI + ai-bridge + realtime bus + mock-llm + execution-WS on 11 ports.

**Target:** one TypeScript "Regen Core" process (Electron main/utility process, or a Tauri sidecar):
- binds `127.0.0.1` only
- per-launch random auth token passed to the UI
- strict CORS
- holds all provider keys
- runs SQLite

**Port the real code into it:**
- `server/services/research/*`
- `server/search-engine/{embedder,qdrant-store→sqlite-vec}`
- `server/services/agent/llm.js`

**Drop from the desktop path:**
- Python `apps/api`: replace embeddings with Ollama `nomic-embed-text` or transformers.js
- Redis/BullMQ, Qdrant, Postgres, MinIO

Bring them back only for cloud sync (Phase 5+).

**Trade-off:** less "platform-looking" architecture, but it's the only way 2 people can keep it correct.

### D3. Clean up in place, don't rewrite
Keep the UI shell, design system, avatar, research pipeline and stores that work. Delete (git preserves history):
- dead/duplicate tab stores and shells (`sessionStore`, `workspaceStore`, `RegenBrowser.tsx`, `TabIframeManager`, `EnhancedTabManager`, `TabDragDropWrapper`, `apps/desktop`, `src/backend`, `backend-server.ts`)
- Electron-era `ipc-typed.ts` canned fallbacks
- mock agents (booking/ppt/demo runner)
- trade engine
- `packages/omni-engine` stub
- mock routes

**Target: cut `src/` + `server/` by 40–60%.**

### D4. Ruthless scope cut for 2 people
The blueprint's 12-month roadmap assumes 5–6 people. With 2, aim for a **credible closed beta at month 9–12 with Browser + Intelligence + one excellent agent + Research + Memory.** Explicitly defer:
- Marketplace, revenue sharing, developer portal, enterprise, SSO, cloud sync (except export/import), 3D avatar, wake word, multi-agent zoo (8 agents → ship 2)

### D5. Honesty rule for the UI
- Remove every simulated step, `Math.random` metric and "demo fallback answer".
- If something isn't real, it's hidden behind a flag, not shown.
- This directly serves the blueprint's rule: "don't confuse generating a plan with completing a task".

---

## 5. Phased plan (2 people, ~12 months)

Owner suggestion: **nrbns = runtime/host/agents**, **Trinath = UI/state/tests/CI**. Swap as needed.

### Phase 0 — Stop the bleeding (weeks 1–3) · release tag `v0.2.0-internal`
Runs in parallel with the spike; everything here is runtime-independent.

1. **Security quick fixes**
   - Bind all servers to `127.0.0.1`.
   - Add a per-launch token + auth hook to every route.
   - Restrict CORS to the app origin.
   - Remove all `VITE_*_API_KEY` usage; keys live only in the core process (OS keychain via `keytar`/`safeStorage` or Tauri stronghold).
   - Delete `example.env` VITE keys and replace them with server-side names.
   - Set a real CSP and drop `withGlobalTauri`.
   - Fix the iframe sandbox.
   - DOMPurify every `dangerouslySetInnerHTML`.
   - Remove `new Function`.
   - Sanitize download filenames; use `opener` instead of `cmd /C start`.
   - Remove the console/uncaughtException overrides.
   - Delete the XOR "vault"/"secureStorage" (or disable the feature) until real crypto lands.
2. **Make CI honest and green**
   - Fix the ESLint config.
   - Delete dead workflows: keep `ci.yml` (lint + typecheck + vitest + build) and `release.yml`.
   - Remove `|| true`.
   - Include `tests/**` in vitest or delete stale tests.
   - Add missing test stubs.
   - Delete the 25 broken npm scripts.
3. **Make the truth visible**
   - Verify with `npm run dev` logs which routes actually register (the ESM `require` issue).
   - Rewrite `README`, `ROADMAP`, `CHANGELOG`.
   - Delete `REALTIME_GUARANTEES.md` claims.
   - Pick one version (`0.2.0`).
4. **Delete dead code per D3.** One PR per area, each must keep CI green.

**Exit gate:**
- CI green on Win/mac/Linux
- no server reachable from LAN
- no secrets in `dist/`: `grep -r "sk-\|VITE_.*KEY" dist` returns nothing
- LOC reduced ≥30%

### Phase 1 — Runtime spike + decision (weeks 2–4, overlaps Phase 0)
Per D1. Output: decision memo with measurements, committed to `docs/adr/0001-runtime.md`.

### Phase 2 — Browser foundation, "Regen 2.1 Stable Browser" (months 2–4)
One tab model: `src/state/tabsStore.ts` + per-tab nav state owned by the host and pushed to the UI via events. No more 120 ms polling (`tabWebviewSync.ts`).

**P0 items:**
- **Navigation:** back/forward/reload/**stop** driven by native nav events (not JS eval).
- **Tabs:** pin/reorder/group in the live shell; remove the 12-tab cap.
- **Windows:** multi-window.
- **Session:** restore + crash recovery (journal to SQLite every change).
- **History:** real, SQLite + FTS5; reuse the existing schema in `src-tauri/src/db.rs` or port it.
- **Downloads:** page-initiated with progress/resume; replace `MOCK_DOWNLOADS`/`MOCK_HISTORY` routes.
- **Permissions:** site permission prompts + per-site settings.
- **Search:** configurable search providers.
- **Private:** incognito windows that persist nothing.
- **Reader:** reader mode via Mozilla Readability (already a common dep; check `src/` usage).

**Storage:** move persistent stores from localStorage to SQLite in the core process; one schema with migrations (`migrations/` exists, reuse).

**Tests:** Playwright e2e (Electron: `_electron` launcher; Tauri: WebDriver) covering 25 critical flows. Run on all 3 OSes in CI.

**Release gate (from blueprint §6, adapted):**
- 100% critical nav tests pass
- 8-hour soak with 30 tabs without crash
- restore works after `kill -9`
- cold start < 3s on a reference laptop

Ship signed builds with a working auto-updater (generate real keys, Windows code-signing cert, Apple notarization).

### Phase 3 — Intelligence core + ONE real agent, "Regen 2.2" (months 4–6)
1. **Model router (single module in core process)**
   - providers: Ollama (local default), Anthropic, OpenAI, OpenRouter-compatible
   - streaming, timeouts, cost/token metering, fallback
   - fix invalid model ids (`services/llmClient.ts` uses `claude-haiku-4.5`)
   - delete the other 5 router paths
2. **Context engine**
   - page text extraction (Readability) from the active tab via host API
   - selection; open-tab list; current workspace
   - explicit per-site "AI may read this page" permission, default on for active tab only on user request
3. **Intent:** keep regex fast-path (`src/lib/command/IntentRouter.ts`), add LLM classification with a structured output schema.
4. **Browser Agent v1 (the one agent that must work)**
   - **Tool interface:** `read_page`, `find`, `click`, `type`, `scroll`, `navigate`, `open_tab`, `extract_table`, implemented on CDP against the *tab* webview (not the shell document).
   - **Prompt-injection defense:**
     - page content passed as untrusted data
     - tool-call allowlist per task
     - no cross-origin navigation without approval
   - **Approval UI:** a real listener for ToolGuard `tool:consent:request` (`src/lib/security/ToolGuard.ts`); mandatory for submit/purchase/send/delete.
   - **Execution:** step log, cancel, retry, and a **verification step** (re-read DOM to confirm outcome) before reporting success.
   - **ExecutionEngine:** replace `server/execution/ExecutionEngine.cjs` theatre with the real loop.
   - **Audit log:** reuse `src/lib/security/AuditLog.ts`, moved to SQLite.
5. **Benchmark:** 30 scripted tasks across 10 real sites; target ≥80% at 2.2, ≥90% by beta.

### Phase 4 — Memory + Research Studio, "Regen 2.3" (months 6–9)
1. **Memory engine** in SQLite + `sqlite-vec`
   - **Scopes:** personal / project / conversation / browsing.
   - **Opt-in policy:** browsing memory is **opt-in per site/workspace**, not silent.
   - **Embeddings:** local (Ollama `nomic-embed-text`). Delete the bag-of-words and random-vector fallbacks. If no embedder is available, fall back to FTS5 keyword search and label it as keyword search.
   - **Memory UI:** view, search, edit, delete, export (JSON/Markdown), wipe.
   - **Encryption at rest:** SQLCipher, or a key from the OS keychain.
   - **Retrieval eval:** set of 100 Q/A pairs, target ≥90% top-5.
2. **Research Studio**
   - promote the real pipeline (`server/services/research/*`)
   - multi-source compare with citations; PDF (pdfjs-dist already present — drop `pdf-parse`); export MD/PDF/DOCX
   - research projects saved as workspaces
3. **Writing/Research agent (agent #2):** reuses Browser Agent tools + research pipeline.

### Phase 5 — Redix (measured), MCP, Voice, Beta (months 9–12)
1. **Redix v1 — real resource governance**
   - tab discard/suspend via host API (Electron `webContents` lifecycle / WebView2 `TrySuspend`)
   - per-tab memory/CPU metrics from the host, battery-aware scheduling of AI jobs, local vs cloud model routing by load
   - remove all `random` metrics
   - publish benchmarks vs Chrome/Edge on fixed hardware before any "lower RAM" claim
2. **MCP:** Regen as an MCP *client* (connect user's MCP servers as agent tools, behind the same permission model). An MCP *server* exposing Regen tools comes later.
3. **Voice:**
   - Whisper (local via whisper.cpp or API) in a separate process
   - TTS
   - push-to-talk first
   - avatar stays UI-only and must not touch the browsing process
   - wake word deferred
4. **Closed beta (50–200 users)**
   - opt-in crash reporting (Sentry, single major version)
   - feedback channel
   - security review by an external part-time specialist

### Explicitly deferred to after beta
Plugin marketplace, revenue share, SDK/developer portal, cloud sync/accounts (beyond export/import), Teams/Enterprise/SSO, 3D avatar, wake word, the other 6 blueprint agents, Android.

---

## 6. Corrections to raise with nrbns on the blueprint
- **Stack:** "Electron, if current V2 supports it well". V2 is Tauri, not Electron; the spike decides.
- **Redis/BullMQ/PostgreSQL:** belong to cloud sync only, not the desktop core.
- **Timeline:** the 12-month roadmap needs ~5 people. With 2, months 1–12 deliver roughly the blueprint's V2.1–V2.3 + parts of V2.4/2.5. V3.0 "Personal Intelligence OS MVP" is realistically month 15–18.
- **Credibility:** Redix and "realtime guarantees" claims must be removed from docs until benchmarked. Investors and users will test them.
- **Budget:** "Solo founder + contractors ₹8–15 lakh" fits this plan, if spent on code-signing certs (~₹30–60k/yr), Apple dev account, CI minutes on 3 OSes, and a part-time security reviewer, not on hiring.

---

## 7. First 10 working days (concrete)
1. Day 1: run `npm install && npm run dev`, capture :4000 logs, confirm which routes register (ESM `require` issue) and whether `cargo tauri build` succeeds (devtools feature, CSP, externals).
2. Days 1–3: security PR (localhost bind, token auth, CORS, keys out of `VITE_*`, CSP, path sanitizing, remove error swallowing).
3. Days 2–4: CI PR (ESLint fix, one `ci.yml` matrix win/mac/ubuntu, delete dead workflows and scripts).
4. Days 3–10: runtime spike (nrbns) in `spikes/electron-host` and `spikes/tauri-host` branches.
5. Days 4–10: dead-code deletion PRs (Trinath), one per area, CI green each time.
6. Day 10: ADR-0001 runtime decision; tag `v0.2.0-internal`.

---

## 8. Verification (how we know each phase is done)
- **CI on every PR:** lint, typecheck (renderer + core, no `@ts-nocheck` in touched files), vitest incl. `tests/**`, Playwright e2e on Windows/macOS/Linux, build + `dist` secret scan.
- **Security checks per release:**
  - `nmap 127.0.0.1` / LAN scan shows no open ports to LAN
  - unauthenticated request to core returns 401
  - CSP present in built app
  - `grep` of bundle for key patterns is empty
- **Phase gates:** the measurable targets in §5 (nav test pass rate, 8h soak, restore after `kill -9`, startup <3s, agent benchmark ≥80/90%, memory retrieval ≥90%), recorded in `docs/benchmarks/` per release on named reference hardware.
- **Honesty audit before each tag:** `grep -rn "mock\|simulate\|Math.random\|demo fallback" src server` reviewed; any hit in a user-visible path is either removed or behind a dev flag.
