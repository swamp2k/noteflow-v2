# Agent Handoff Log

Chronological log of work across agent sessions. Append a new entry before finishing or handing off any task.

---

## 2026-11-30 — Project Baseline & Documentation Unification
- **Agent:** Execution Worker (Antigravity / Gemini)
- **Summary of changes:**
  - Audited `AGENTS.md` and `CLAUDE.md` (and their recent git history) against the live codebase (`package.json`, `wrangler.toml`, `schema.sql`, `worker/`, `public/`, `noteflow-widget/`, `.github/workflows/widget-build.yml`).
  - Consolidated and fact-checked all guidance into `AGENTS.md` (UTF-8 without BOM/mojibake) as the single source of truth.
  - Replaced `CLAUDE.md` with an `@AGENTS.md` pointer stub.
  - Created `docs/AGENT_LOG.md` with initial baseline + session entry.
- **Current project state (verified):**
  - Cloudflare Worker (`noteflow-api`, entry `worker/index.js`, 14 handlers in `worker/handlers/`, 4 helpers in `worker/lib/`) bound to D1 `DB` (`noteflow`) and R2 `ATTACHMENTS` (`noteflow-attachments`), with hourly cron `0 * * * *` and Cloudflare Email Routing `email()` export.
  - Cloudflare Pages (`noteflow-v2`, output dir `public/`) with standalone `index.html`, `tracker.html`, `tagcloud.html`, shared `nav.js`, 17 plain global scripts in `public/js/`, and byte-identical v27 service worker copies (`/service-worker.js`, `public/service-worker.js`, `worker/handlers/public.js`).
  - Android companion widget (`noteflow-widget/`, Expo SDK `^56.0.0`, `react-native-android-widget` `^0.20.3`) with WorkManager refresh, AsyncStorage task fallback cache, and restored `↺` refresh button; built via EAS (`widget-build.yml`).
  - Active `NOW.md` bookmark notes pending post-deploy verification of PDF and image Android PWA shares (from PR #10).
- **Gotchas / Decisions:**
  - Dropped stale/contradicted claims from old docs: `react-native-android-widget` version `0.17.1` → `^0.20.3`; handler module count `11` → `14` (added `ical.js` entry); `/api/project-ai` → `/api/projects/ai*`; `/api/boot` 4-field shape → 5-field shape (includes `taskAlertCount`); stale claim that the widget `↺` refresh button was removed (it was restored in `d876aaa`); and the old rule requiring `AGENTS.md` and `CLAUDE.md` to stay identical.
  - Note: `wrangler.toml` line 27 still has a legacy inline comment (`# every hour — handler checks notif_send_time per user`), and `public/js/state.js` still carries inert default properties (`voyageApiKey`, `notif_send_time`, `notif_trigger_*`); left untouched outside doc scope.
- **Next steps:**
  - Review and merge `chore/unify-agent-docs` when ready.
  - Verify PDF and image Android PWA share-target behavior post-deploy (tracked in `NOW.md`).
