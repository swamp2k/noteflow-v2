# NoteFlow — AI Assistant Onboarding Guide

This file is the single source of truth for working on the NoteFlow codebase. Read it fully before making any changes.

---

## Keeping This File & Session Logs Current

**Update `AGENTS.md` as part of every architectural or structural change.** When you add a feature, change a data model, rename a function, add/remove a setting key, add a route, bump the service worker version, or alter a frontend/backend pattern — update the relevant section here in the same commit. Do **not** add project-specific guidance to `CLAUDE.md` (it points directly to `@AGENTS.md`).

Specifically update when:
- A new D1 table or column is added (also update `schema.sql` reference)
- A settings key is added, renamed, or removed
- A new route is added to a worker handler
- A frontend pattern, script load order, or boot sequence changes
- A common mistake or invariant is discovered
- The service worker version is bumped (keep all 3 SW copies byte-identical)

### Session Coordination & Hivemind Log
- Read `AGENTS.md`, `docs/AGENT_LOG.md`, and `NOW.md` at the start of each session.
- Update `NOW.md` before ending a session when active task state changes, preserving relevant existing content.
- Append a concise entry to `docs/AGENT_LOG.md` (Date, Agent used, Summary of changes, Gotchas/Decisions, Next steps) before finishing or handing off work.
- Leave nested instruction files unchanged unless explicitly directed otherwise.

---

## What This Project Is

NoteFlow is a personal PWA note-taking, task, and tracker app for a single user (`martin@jeppesen.cc`). It runs on Cloudflare infrastructure:
- **Frontend (`public/`)**: Vanilla HTML, CSS, and JS hosted on Cloudflare Pages (no framework, no bundler, no frontend npm dependencies).
- **Backend (`worker/`)**: Cloudflare Worker (ES modules) backed by D1, R2, and Cloudflare Email Routing.
- **Android Companion (`noteflow-widget/`)**: Expo / React Native home-screen widget app.

**Live URLs:**
- PWA: `https://notes.jeppesen.cc` (CNAME → `noteflow-v2.pages.dev`)
- API Worker: `https://noteflow-api.jeppesen.cc`

---

## Repository Structure

```text
noteflow-v2/
├── AGENTS.md                   ← Single source of truth for AI assistants
├── CLAUDE.md                   ← Stub pointing to @AGENTS.md
├── NOW.md                      ← Active session handoff bookmark
├── wrangler.toml               ← Cloudflare Worker & Pages build config
├── package.json                ← Root Worker runtime deps (postal-mime, claude)
├── schema.sql                  ← D1 schema reference (never auto-run)
├── service-worker.js           ← Root copy of browser SW (must match public/service-worker.js & worker/handlers/public.js)
├── worker.js                   ← Legacy unreferenced monolith (wrangler.toml main is worker/index.js; do not edit)
├── .github/workflows/
│   └── widget-build.yml        ← EAS Android preview APK workflow (triggers on main push to noteflow-widget/**)
├── docs/
│   ├── AGENT_LOG.md            ← Cross-session agent handoff log
│   └── kwgt-setup.md           ← KWGT Android widget setup guide
├── documentation/
│   └── NOTEFLOW-DOCS.md        ← Historical v1.4 architecture reference
├── worker/                     ← Cloudflare Worker (ES modules, entry: worker/index.js)
│   ├── index.js                ← Router + fetch(), scheduled() cron, and email() inbound handlers
│   ├── lib/
│   │   ├── utils.js            ← nanoid, extractTags, corsHeaders, openCors, json, jsonOpen, err, errOpen, sha256hex
│   │   ├── auth.js             ← checkPartnerPassword, resolveModel, verifyJWT, ensureUser
│   │   ├── ai.js               ← ensureTagEmbeddingsTable, buildTrackerContext, callTrackerAI, callPartnerAI, shouldIndex, indexDocument, buildProjectContext
│   │   └── notifications.js    ← runTaskNotifications(env) — hourly per-task notification cron handler
│   └── handlers/               ← 14 route handler modules
│       ├── attachments.js      ← GET/POST /api/attachments, GET/DELETE /api/attachments/:id, GET /api/attachments/:id/index, POST /api/admin/reindex
│       ├── email-inbound.js    ← handleInboundEmail() — Cloudflare Email Routing → email-task notes + attachments
│       ├── email.js            ← POST /api/email/send (via Resend)
│       ├── ical.js             ← GET /api/ical/tasks.ics (pre-auth, widget-token auth)
│       ├── notes.js            ← GET/POST /api/notes, GET/PATCH/DELETE /api/notes/:id, PATCH /api/notes/:id/complete, GET /api/notes/version, POST /api/notes/tag-contexts
│       ├── partner.js          ← Pre-auth: GET /partner, /api/partner/:token/*; Auth: /api/trackers/:id/partner-tokens
│       ├── project-ai.js       ← GET/DELETE /api/projects/ai/conversation, POST /api/projects/ai
│       ├── public.js           ← Pre-auth: /service-worker.js, /icon-*.png, /pwa/manifest.json, /api/public/note/:id (HTML), /api/public/notes/:id (JSON), /api/public/attachments/:id
│       ├── push.js             ← GET /api/push/vapid-key, POST/DELETE /api/push/subscribe
│       ├── search.js           ← POST /api/search, POST /api/notes/autotag
│       ├── tags.js             ← GET /api/tags, GET /api/tags/graph, POST /api/tags/contexts, POST /api/tags/voyage-embed, GET /api/tags/embeddings/status, GET/PUT/DELETE /api/tags/embeddings
│       ├── tracker.js          ← /api/trackers, /api/trackers/:id, /export, /notes, /conversation, /ai
│       ├── user.js             ← GET /api/boot, GET /api/me, GET/PUT /api/user/settings
│       └── widget.js           ← Pre-auth (widget token): GET /api/widget/tasks, POST /api/widget/tasks/:id/complete; Auth: GET /api/widget/token/full, GET/POST/DELETE /api/widget/token
├── public/                     ← Cloudflare Pages static root (pages_build_output_dir = "public")
│   ├── _redirects              ← Pages rewrite (/note/* -> /index.html 200)
│   ├── index.html              ← Main notes/tasks app (no inline JS except marked/boot setup)
│   ├── tracker.html            ← Standalone Tracker page
│   ├── tagcloud.html           ← Standalone Tag Cloud / Semantic / Embeddings page
│   ├── nav.js                  ← Shared sidebar — loaded by all three HTML pages
│   ├── service-worker.js       ← Browser service worker (v27)
│   └── js/                     ← 17 plain <script> modules sharing global window scope
│       ├── state.js            ← Global state & config (API_BASE, SHARE_BASE, allMemos, settings, etc.)
│       ├── api.js              ← getCFToken, authHeaders, apiGet, apiPatch, apiPost, apiDelete, uploadAttachment
│       ├── utils.js            ← attachmentUrl, isImageAttachment, escHtml, fileIcon, toast, formatDate
│       ├── cache.js            ← getCachedVersion, setCachedVersion, clearNotesCache, checkCacheVersion, saveNotesCache, loadNotesCache, saveTasksCache, loadTasksCache, getAttachmentBlob, prefetchOfflineCache
│       ├── settings.js         ← saveSettings, saveSettingsNow, loadSettings, applyTheme, applyFeedWidth, applyFontFamily, syncSettingsControls, initSettingsControls
│       ├── email.js            ← sendNoteByEmail
│       ├── account.js          ← renderTrackerNav, loadTrackers, loadAccountInfo
│       ├── composer.js         ← aiTags, addFile, renderImagePreviews, mdInsert, attachMdToolbar, setupComposer IIFE
│       ├── notes.js            ← loadMemos, fetchAllMemos, getViewTitle, toggleArchive, confirmDelete, renderFeed, updateCard, removeCard
│       ├── card.js             ← buildCard, makeActionBtn, openProjectPopover, openMorePopover, toggleTag, openShareModal, swipe-left IIFE
│       ├── tasks.js            ← renderTasksFeed, openTasksOverlay, closeTasksOverlay, openTaskDetail, quickAddTask, completeTask, saveTaskFields, buildTaskCard, buildTaskRow
│       ├── lightbox.js         ← openLightbox, openFilePreview, renderLightbox, closeLightbox, paste handler, touch/zoom IIFE
│       ├── view-nav.js         ← renderProjectsNav, initCollapsibleSections, switchView, initNavItems, infiniteObserver
│       ├── offline.js          ← ensureOfflineUI, setOffline, updateQueueBadge, checkSharePending
│       ├── project-ai.js       ← initProjectAI, updateProjectAIVisibility, loadProjectConversation, sendProjectAI
│       ├── push.js             ← subscribeToPush, unsubscribeFromPush (Web Push)
│       └── app.js              ← marked.use() config, checkPublicShare, initAuth(), boot sequence, SW registration
└── noteflow-widget/            ← Android companion app (Expo SDK ^56, RN 0.85, React 19)
    ├── app.json                ← Expo config (package: cc.jeppesen.noteflow.widget, compileSdk 36, targetSdk 35, minSdk 26, react-native-android-widget + expo-background-task)
    ├── eas.json                ← EAS build profiles (development APK, preview APK, production AAB)
    ├── package.json            ← Scripts: start, android, build; react-native-android-widget ^0.20.3
    ├── app/
    │   ├── _layout.tsx         ← Root layout (ErrorBoundary + header; uses <Slot/>, NOT <Stack/> — Stack's SceneView crashed on boot; re-registers WorkManager task on open)
    │   └── index.tsx           ← Setup screen (API URL + App URL + token + text size, Save & Test, pull-to-refresh check)
    ├── constants/theme.ts      ← Color palette
    └── widget/
        ├── TasksWidget.tsx     ← Widget UI (FlexWidget/ListWidget; deep links via app_url; ↺ WIDGET_REFRESH button; textSize prop)
        ├── tasksBridge.ts      ← fetchTasks() (api_url + AsyncStorage cache fallback), getTextSize(), formatDue()/isOverdue()
        └── widgetTaskHandler.ts← registerWidgetTaskHandler + WorkManager background refresh (~30m minimumInterval)
```

---

## Deployment & Build Commands

Both the Worker and Cloudflare Pages deploy **automatically on every push to `main`** of `github.com:swamp2k/noteflow-v2`.

**Pages build output directory is `public`** (set in `wrangler.toml`) — root-level files (`wrangler.toml`, `AGENTS.md`, `CLAUDE.md`, etc.) and `worker/` are **not** served publicly.

**Manual deployment (fallback only):**
```bash
# Worker
npx wrangler deploy

# Pages
npx wrangler pages deploy public --project-name noteflow-v2 --commit-dirty=true
```

**Android widget (`noteflow-widget/`):**
- CI: `.github/workflows/widget-build.yml` runs `eas build --platform android --profile preview --non-interactive` on push to `main` touching `noteflow-widget/**` (requires `EXPO_TOKEN` secret), or manually via `workflow_dispatch`.
- Local scripts (from `noteflow-widget/`):
  - `npm start` → `expo start`
  - `npm run android` → `expo run:android`
  - `npm run build` → `eas build --platform android --profile preview`

**Deployment rules:**
- **Never use the Cloudflare Dashboard Quick Edit** to deploy the worker — always use `wrangler` CLI or GitHub auto-deploy (the dashboard can corrupt ES module format).
- Do not reference the decommissioned Pages project `noteflow-frontend-dge`.

---

## Cloudflare Resources & Bindings (`wrangler.toml`)

| Resource | Binding / Value |
|----------|-----------------|
| Account ID | `98b26d7882ddf77fcd45529f35b11202` |
| Compatibility Date | `2024-01-01` |
| D1 Database (`DB`) | `noteflow` / ID: `075788a4-1d08-458e-9622-e10c561ee481` |
| R2 Bucket (`ATTACHMENTS`) | `noteflow-attachments` |
| Worker Name | `noteflow-api` (`main = "worker/index.js"`) |
| Cron Trigger | `crons = ["0 * * * *"]` (hourly) |
| Pages Project | `noteflow-v2` (output dir: `public`) |
| GitHub Repository | `github.com:swamp2k/noteflow-v2` |
| CF Access Team | `https://hadus.cloudflareaccess.com` |
| CF Access AUD | `3ec90fd4d44c80d81b5b2e35387ed0160410ea878adb234279738b647bba19b5` |

### Worker Secrets (`npx wrangler secret put <NAME>`)
- `TEAM_DOMAIN` — Cloudflare Access team URL (`https://hadus.cloudflareaccess.com`)
- `POLICY_AUD` — CF Access audience tag(s) (comma-separated supported by `verifyJWT`)
- `ANTHROPIC_KEY` — Anthropic API key (AI autotag, document OCR/extraction, tracker AI, project AI)
- `VOYAGE_KEY` — Voyage AI key (`voyage-4` tag embeddings)
- `RESEND_KEY` — Resend API key (email send & task notifications)
- `RESEND_FROM` — Sender address (defaults to `NoteFlow <noteflow@jeppesen.cc>` in `notifications.js`)
- `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` — Web Push VAPID keys and subject (`mailto:martin@jeppesen.cc`)
- `MIGRATION_KEY` *(optional)* — Bearer override in `worker/index.js` paired with `X-Migration-User` header

---

## Architecture Rules (Critical)

1. **D1 is the source of truth for ALL settings.**
   Settings live as JSON in `user_settings.data`. The browser caches **only** `theme`, `fontFamily`, `feedMaxWidth`, and `mobileFontSize` in `localStorage` under `noteflow_display_prefs` for instant boot-time theming. `saveSettings()` / `saveSettingsNow()` enforce `if (!_settingsLoaded) return;` so defaults never overwrite D1 before `/api/boot` completes.
2. **No browser-side API keys.**
   All AI calls (Anthropic, Voyage embeddings) are proxied through the worker (`POST /api/tags/voyage-embed`, `POST /api/notes/autotag`, `POST /api/projects/ai`, `POST /api/trackers/:id/ai`).
3. **Each HTML page is standalone.**
   `index.html`, `tracker.html`, and `tagcloud.html` have independent boot sequences, settings loading, auth, and theme application. Do not reference `index.html`-only DOM IDs (`#feed`, `#load-more`, `#composer`, `#settings-page`, `main`) from `tracker.html` or `tagcloud.html`.
4. **`nav.js` must not override page functions.**
   `nav.js` loads last and defines globals only if absent:
   ```javascript
   if (!window.renderTrackerNav) { window.renderTrackerNav = function(...) {...}; }
   ```
5. **The Service Worker only caches the root path.**
   Navigation caching intercepts only `/` and `/index.html` using a **network-first** strategy (with offline cache fallback). Never intercept `/tracker.html` or `/tagcloud.html`, and never switch the shell back to cache-first (cache-first traps users on stale HTML missing newly deployed DOM elements).

---

## Auth Flow

1. User visits `notes.jeppesen.cc` — Cloudflare Access intercepts and issues the `CF_Authorization` cookie (JWT).
2. Frontend reads `CF_Authorization` (or `Cf-Access-Jwt-Assertion`) and sends `Authorization: Bearer <jwt>` on API calls (`public/js/api.js`).
3. `verifyJWT(request, env)` (`worker/lib/auth.js`) verifies the signature against `${env.TEAM_DOMAIN}/cdn-cgi/access/certs`, checks `exp`, and validates `aud` against `POLICY_AUD`.
4. `ensureUser(env.DB, claims)` resolves `identity_aliases` (if mapped) or uses `claims.email` as `userId`, inserting into `users` if new.

---

## Boot Sequence (`public/js/app.js`)

Each page makes one combined boot request on load:
```text
GET /api/boot
→ { settings, trackers, version, projectTags, taskAlertCount }
```
Executed via `Promise.all` in `worker/handlers/user.js` across `user_settings`, `tracker_subjects`, `notes`, `note_tags`, and pending/alert task count.

In `public/js/app.js`:
1. Applies settings (`feedMaxWidth`, `fontFamily`, `theme`, `mobileFontSize`, `showTags`) and caches `DISPLAY_PREF_KEYS` to `localStorage`.
2. Checks `boot.version` against `getCachedVersion()` and clears `noteflow_notes_cache` if stale.
3. Populates sidebar (`renderTrackerNav()`, `renderProjectsNav()`) and tasks badge (`updateTasksNavBadge(boot.taskAlertCount || 0)`).
4. Checks `?q=` search param; otherwise checks URL hash deep-links (priority over `?v=`):
   - `#/tasks` → switches to `tasks` view
   - `#/task/<id>` → switches to `tasks` view, calls `openTaskDetail(id)` after 300ms
   - `#/new-task` → switches to `tasks` view, calls `quickAddTask()` after 300ms
   - `#/new-note` → stays on notes view, focuses `#composer-textarea` after 300ms
5. Otherwise restores `?v=` (and `?t=` for tag view). If `currentView === 'tasks'`, hides `#composer` and `#load-more` and calls `renderTasksFeed()`; otherwise calls `loadMemos()` (and `loadProjectConversation(currentTag)` for `project:*` views).

**Critical:** Never call `loadMemos()` when `currentView === 'tasks'`.

---

## Worker Handler Pattern

Each handler in `worker/handlers/` exports an async function returning a `Response` or `null`:
```javascript
export async function fooHandler(request, env, ctx, url, path, method, userId, origin) {
  if (path === "/api/foo" && method === "GET") {
    return json({ ... }, 200, origin);
  }
  return null;
}
```
`worker/index.js` calls handlers sequentially; the first non-null response wins, and `index.js` emits the final `404` if none match.

**Pre-auth handlers in `worker/index.js`:**
- `publicHandler`: `/service-worker.js`, `/icon-*.png`, `/pwa/*`, `/api/public/*`
- `partnerHandler` (called twice — pre-auth and post-auth): pre-auth handles `/partner` and `/api/partner/:token/*`; post-auth handles `/api/trackers/:id/partner-tokens` (guarded by `if (!userId) return null`).
- `widgetHandler` (called twice — pre-auth and post-auth): pre-auth handles `GET /api/widget/tasks?token=...` and `POST /api/widget/tasks/:id/complete?token=...`; post-auth handles `GET /api/widget/token/full` and `GET/POST/DELETE /api/widget/token` (guarded by `if (!userId) return null`).
- `icalHandler`: `GET /api/ical/tasks.ics?token=...` (authenticates via `widget_tokens`).

---

## Frontend JS Module Pattern (`public/js/`)

All 17 files in `public/js/` are plain `<script src>` tags in `public/index.html` sharing the global `window` scope (no `import`/`export`). Load order at the bottom of `<body>`:
1. `state.js` (must be first)
2. `api.js`, `utils.js`, `cache.js`
3. `settings.js`, `email.js`, `account.js`
4. `composer.js?v=27`, `notes.js`, `card.js`
5. `tasks.js`, `lightbox.js`, `view-nav.js`, `offline.js?v=27`
6. `project-ai.js`, `push.js`
7. `app.js` (must be last, followed by `window.NAV_PAGE = 'index'` and `nav.js`)

---

## Key Frontend & Feature Patterns

### Attachment paste, upload & PWA share target
1. **Composer (`composer.js`, `lightbox.js`)**: Paste handler catches clipboard `kind === 'file'` items and calls `addFile()`. Files queue in `pendingImages` and upload via `uploadAttachment()` after the note is saved. File-only notes are allowed, and failed uploads remain pending for retry against the created note.
2. **Inline note editor (`card.js`)**: Paste on `inlineTextarea` and attach button queue files in `inlinePendingFiles`, previewed via `renderInlinePreviews()` and uploaded on Save.
3. **Task detail modal (`tasks.js`)**: `openTaskDetail()` renders `task.attachments` in `#td-attachment-list`, supports `#td-attach-btn` / `#td-file-input` and paste on `#td-textarea` (immediate upload), and delete via `DELETE /api/attachments/:id`. Uses `.onclick`/`.onchange`/`.onpaste` assignment to avoid listener stacking.
4. **Android PWA share target (`service-worker.js` + `offline.js`)**: `POST /share-target` with files stores each share as a multipart `FormData` payload in Cache Storage (`noteflow-shares-v1`) keyed by UUID and redirects (`303`) with `?share=<uuid>`, which `checkSharePending()` claims into the composer. Text-only shares retain direct API posting + IndexedDB offline queue fallback.

### Targeted card updates & mobile swipe-to-archive
- For single-note updates/deletes, use `updateCard(memo)` / `removeCard(memoId)` rather than `renderFeed()`.
- For tasks, `openTaskDetail()` maintains a `liveTask` copy and uses a `MutationObserver` on modal close to replace the card/row via `buildTaskCard(liveTask)` / `buildTaskRow(liveTask, ...)`.
- Mobile swipe-left-to-archive (`card.js` IIFE): event delegation on `.memo-card`, 80px horizontal threshold (excludes `button, a, input, textarea, select, label`), `touchmove` uses `{ passive: false }` + `e.preventDefault()`, calls `apiPatch('/notes/' + id, { archived: true })`.

### Note sharing & tags
- Public notes set `visibility = 'PUBLIC'`.
- `SHARE_BASE` (`public/js/state.js`) is `https://noteflow-api.jeppesen.cc/api/public/note`, served by `publicHandler` as a self-contained HTML page (CDN `marked.js`, media from `/api/public/attachments/:id`) so CF Access on `notes.jeppesen.cc` never blocks unauthenticated visitors. Keep CF Access **Bypass** (`Everyone`) on `/api/public/*` (and `/api/widget/tasks`, `/api/ical/tasks.ics`, `/partner`, `/api/partner/*`).
- Special tags in `note_tags`: `project:<name>` (drives Projects sidebar), `hidden`, `starred`, `email-task` (added by inbound email handler).

### Offline cache & `localStorage` keys
- `localStorage` keys: `noteflow_display_prefs` (4 display keys only), `noteflow_notes_cache`, `noteflow_cache_version`, `noteflow_tasks_cache`, `noteflow_task_sort`, `noteflow_task_group`.
- After saving a note, update cache + version:
  ```javascript
  saveNotesCache(allMemos, newVersion);
  setCachedVersion(Math.max(getCachedVersion(), newVersion));
  ```

### Tasks, Notifications, Widget & iCal
- **`settings` keys (D1 `user_settings.data`)**:
  - Display/feed: `infiniteScroll`, `maxHeight`, `theme`, `attachmentsPerPage`, `feedMaxWidth`, `mobileFontSize`, `fontFamily`, `showTags`
  - Offline/tagging/email: `offlineDays`, `offlineCacheAttachments`, `tagCategories`, `tagPeople`, `reminderEmail`, `emailMakePublic`, `emailTaskApprovedSenders`, `_semanticCoords`
  - Tasks & iCal: `tasks_hide_from_main_feed`, `task_subjects`, `tasks_default_subject`, `tasks_show_completed`, `tasks_show_count_badge`, `ical_include_completed`
  - Notifications: `notif_enabled`, `notif_discord_enabled`, `notif_discord_webhook` (SSRF-guarded to `https://discord.com/api/webhooks/`), `notif_email_enabled`, `notif_email_address`, `notif_push_enabled`
  - Legacy inert keys (still initialized in `state.js` defaults for migration, unused by UI/worker): `voyageApiKey`, `notif_send_time`, `notif_trigger_due_today`, `notif_trigger_overdue`, `notif_trigger_due_soon` — **do not** restore these to UI or notification logic.
- **Tasks card & modal (`public/js/tasks.js`)**:
  - `buildTaskCard()` renders checkbox + title, display-only subject badge (`SUBJECT_PALETTE` hash from `priority`), `dueDateChip()`, notification chip (when both `notif_days_before` and `notif_time` are set), and tags. Clicking the card opens `openTaskDetail()`.
  - `openTaskDetail()` saves content on blur; `due_date`, `priority` (subject), and `notif_days_before`+`notif_time` on change.
- **Tasks API (`GET /api/notes`)**: `?is_task=1`, `?completed=1`, `?hide_tasks=1`, `?sort=subject|priority|due_date|title|created|modified|completed`. `PATCH /api/notes/:id/complete` toggles `completed_at` (ISO 8601 TEXT, while `created_at`/`updated_at` are INTEGER Unix seconds).
- **Per-task cron notifications (`worker/lib/notifications.js`)**: Hourly cron (`0 * * * *`) fires for incomplete, non-archived tasks where `notif_days_before`, `notif_time`, and `due_date` are all non-null and `due_date - notif_days_before` equals today UTC AND `notif_time` hour matches `now.getUTCHours()`.
- **Widget API (`worker/handlers/widget.js`)**:
  - `GET /api/widget/tasks?token=<token>&tzoffset=<min>` → `{ tasks: [{ id, title, content, due, due_at, subject, due_label, overdue }] }` (max 20 incomplete non-archived tasks, sorted by `due_date ASC`). Used by `noteflow-widget`, KWGT (`docs/kwgt-setup.md`), and Make.com.
  - `POST /api/widget/tasks/:id/complete?token=<token>` → `{ ok: true }` (body `{ completed?: boolean }`, defaults `true`).
  - `GET /api/widget/token` returns `{ exists, preview }`; `GET /api/widget/token/full` returns `{ token }`; `POST /api/widget/token` generates; `DELETE /api/widget/token` revokes.
- **iCal feed (`worker/handlers/ical.js`)**: `GET /api/ical/tasks.ics?token=<token>` returns tasks with `due_date` (honoring `ical_include_completed`). Must keep `no-cache, no-store` headers; maps `priority` (subject) to `CATEGORIES`, not iCal `PRIORITY`.

### Android Widget Specifics (`noteflow-widget/`)
- AsyncStorage keys: `noteflow_api_url` (API base), `noteflow_app_url` (PWA base for deep links `#/task/:id`, `#/new-task`, `#/tasks`), `noteflow_token`, `noteflow_url` (legacy fallback kept in sync), `noteflow_text_size` (`'small' | 'medium' | 'large'`), `noteflow_widget_tasks_cache` (fallback cache so offline/errors don't blank the widget).
- Refresh behavior: WorkManager periodic task (`expo-background-task`, ~30m `minimumInterval`) registered on Save & Test and re-ensured in `_layout.tsx` on app open, plus a header `↺` (`WIDGET_REFRESH`) button on `TasksWidget.tsx` and pull-to-refresh connectivity test on the setup screen (`index.tsx`). Battery optimization should be set to Unrestricted on Android for reliable background wakeups.

---

## `nav.js`, `tracker.html`, and `tagcloud.html` Contracts

- **`nav.js`**: Each page provides `<aside id="sidebar"></aside>`, sets `window.NAV_PAGE = 'index' | 'tracker' | 'tagcloud'`, loads `/nav.js`, and after boot calls `renderTrackerNav(...)`, `renderProjectsNav(...)`, and `initCollapsibleSections()`. `index.html` also relies on `initNavItems()`.
- **`tracker.html`**: Defines global `let trackers = []` before `renderTrackerNav()`. Supports `?id=<tracker_id>` (`switchToTracker(tr)`) and `?new=1` (`openNewTrackerModal()`). `leaveTrackerView()` is a no-op in standalone mode.
- **`tagcloud.html`**: Defines `SPECIAL_TAGS = ['hidden', 'starred']` locally. Calls worker proxy `POST /api/tags/voyage-embed` via `voyageEmbed()`. Layout uses `#tag-cloud-page` (`display: flex !important`). Lazy-loads D3 via `loadD3()` for `buildForceGraph()`, `buildSemanticGraph()`, and `tcIndexTags()`.

---

## D1 Schema & Query Patterns (`schema.sql`)

Key tables in `schema.sql`: `users`, `notes`, `note_tags`, `attachments`, `document_index`, `tag_embeddings`, `user_settings`, `tracker_subjects`, `tracker_notes`, `tracker_conversations`, `tracker_share_tokens`, `tracker_partner_conversations`, `project_ai_conversations`, `widget_tokens`, `push_subscriptions` (plus `identity_aliases` queried in `worker/lib/auth.js`).

Task columns on `notes`:
```sql
is_task           INTEGER NOT NULL DEFAULT 0,
due_date          TEXT,           -- ISO 8601 date "YYYY-MM-DD", nullable
priority          TEXT,           -- user-defined subject/category label, NULL=none (column stores TEXT)
completed_at      TEXT,           -- ISO 8601 datetime, NULL=incomplete
notif_days_before INTEGER,        -- days before due_date to notify (0=on day), NULL=disabled
notif_time        TEXT            -- "HH:MM" UTC, NULL=disabled
```

D1 migrations are **never auto-run** — apply schema changes manually with `npx wrangler d1 execute noteflow --command "..."`.

Anthropic tracker/partner calls (`worker/lib/ai.js`) use `anthropic-beta: prompt-caching-2024-07-31` with `cache_control: { type: "ephemeral" }` on system context blocks.

---

## Common Mistakes to Avoid

1. **Never call `renderFeed()` in a loop or after single-note updates** — use `updateCard(memo)` / `removeCard(memoId)`.
2. **Never store settings in `localStorage`** — only `noteflow_display_prefs` (the 4 display keys) belongs there.
3. **Never reference `index.html`-only DOM IDs from `tracker.html` or `tagcloud.html`**.
4. **Never let the Service Worker intercept `/tracker.html` or `/tagcloud.html`**, and **never switch `/` navigation away from network-first**.
5. **Keep all 3 Service Worker copies byte-identical** (`/service-worker.js`, `/public/service-worker.js`, and `SERVICE_WORKER_JS` in `worker/handlers/public.js`), bump both the line-1 comment and `CACHE_NAME`, and run `node --check worker/handlers/public.js` after editing.
6. **Never define a function in `nav.js` that overwrites a page-defined global** — use `if (!window.fn) { ... }`.
7. **Never call `saveSettings()` before `_settingsLoaded = true`**.
8. **Never expose `VOYAGE_KEY` or other secrets in the UI** (`voyageApiKey` in `state.js` is inert).
9. **Never add `export`/`import` to `public/js/*.js`** (they are plain global scripts).
10. **Return `null` for unmatched routes in worker handlers** — `worker/index.js` returns the 404.
11. **Preserve the `tasks-overlay-open` body class toggle** in `openTasksOverlay()`/`closeTasksOverlay()` so `#toast` repositions to `top: 20px` on mobile.
12. **Never call `loadMemos()` when `currentView === 'tasks'`** — use `renderTasksFeed()`.
13. **Never re-enable `notif_send_time` or `notif_trigger_*`** — notifications are strictly per-task (`notif_days_before` + `notif_time`).
14. **Never allow CDN caching on `/api/ical/tasks.ics`** — keep `no-cache, no-store`.
15. **Never return `p256dh` or `auth_key` from `/api/push/vapid-key`** — only `{ publicKey }`.

---

## Verification Checklist After Any Change

- [ ] Syntax-check all worker JS: `node --check worker/index.js && node --check worker/lib/*.js && node --check worker/handlers/*.js`
- [ ] Verify service worker copies match: `diff -u service-worker.js public/service-worker.js` (and matches `SERVICE_WORKER_JS` in `worker/handlers/public.js`)
- [ ] If touching `noteflow-widget/`, run `npx tsc --noEmit` inside `noteflow-widget/`
- [ ] Settings save and persist across page reload; theme applies on boot without flash
- [ ] Trackers and projects load in sidebar across all three pages (`index.html`, `tracker.html`, `tagcloud.html`)
- [ ] Tasks view survives F5 refresh; modal edits update cards via `MutationObserver`; notification chip renders when configured
- [ ] Service worker does not intercept `tracker.html` or `tagcloud.html`
- [ ] `npx wrangler deploy` (if manually deploying worker) succeeds without errors
