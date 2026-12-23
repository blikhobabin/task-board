# My tasks — instructions for Claude

Boris's personal task board. Site: https://blikhobabin.github.io/task-board/ (GitHub Pages from `main`, root).
Everything is in `index.html` (HTML + CSS + JS, no build). Logos of banks live in `img/`.

## How to work on it
- Change `index.html`, run `node --check` on the extracted `<script>` JS, then check the page in headless Chrome (Playwright) with a mocked `window.supabase` (see "Testing"). Commit and push to `main`; Pages redeploys in 1–2 minutes.
- Data lives in Supabase, not in the repo. Project ref `jxcrjejwsbdmbievuyee` (use the Supabase connector: `execute_sql`). Never put data, passwords or the secret key in the repo; only the publishable key is in the code.
- Make the smallest change asked. Don't redesign things the user didn't mention. Reply to the user in Russian; the board UI is written in English (Settings can switch it to Russian, see «Settings»), task content in Russian.

## Storage
- Table `public.docs(owner uuid, path text, col text generated, data jsonb, updated_at)`, PK `(owner, path)`, RLS: only the signed-in owner. Realtime publication on `docs`. One user in `auth.users` (Boris). Sign-up is off.
- Paths mirror the old claude.ai collections: `tasks/<id>`, `comments/<id>`, `shopping/<id>`, `achievements/<id>`, `notes/<id>`, `vacancies/<id>`, `picks/<id>`, `companies/<id>`, `daily/<YYYY-MM-DD>`, `dailycfg/goals`, `finance/schedule`, `finance/params`, `finance/project`, `hhsync/state`, `gym/<id>`.
- To write data via SQL: `insert into public.docs(owner,path,data) values ((select id from auth.users limit 1),'tasks/92','{...}'::jsonb) on conflict (owner,path) do update set data=excluded.data, updated_at=now();` The open board updates by realtime.
- Images: public bucket `images` (random names). Legacy image ids map to `img/<id>.<ext>` via `LEGACY_IMG`.
- Startup: `vendor/supabase.js` (refreshed by the `Vendor supabase-js` GitHub Action; CDN is only a fallback) loads with `defer`. `makeStore(conn)` shows the copy saved on the device (`localStorage` `tb-cache-<uid>`, `tb-last-uid`) at once, then replaces it with fresh data; network calls retry on Safari "Load failed".
- Saving: `db.doc(p).set/delete` never throw. Each change goes to a queue kept on the device (`localStorage` `tb-pending-<uid>`) until the server confirms it; failed sends retry (2 s … 60 s, on `online`, on return to the tab), and the status bar says "Not synced yet: N changes · saved on this device". Before writing, the queue reads the server copy; if another device changed the doc since, the versions are merged field by field (arrays of objects by `d`, `k` or `id`, e.g. finance rows by date). On wake-up, back online, tab return, realtime rejoin and every 5 min the store re-reads everything (`resync`), since realtime doesn't replay missed events.
- New day: dates (`TODAY`) are fixed at page load; `newDayCheck` reloads the page after midnight when no card is open and nothing is typed. Use `dayNow()` for the real current date.
- The task card asks "Discard changes?" when closed with unsaved edits (Esc, Cancel, click outside, + Subtask). A click that starts inside any dialog and ends outside doesn't close it.
- In code, `makeStore()` gives the old API (`db.doc(p).set/get/delete/onSnapshot`, `db.collection(c).onSnapshot`), so the rest of the code is unchanged from the claude.ai version.

## Data model (key fields)
- Task: `id` (number), `title`, `desc`, `descImgs`, `area`, `who` ("Я" = Boris, also "Настя"), `status` todo/doing/review/done, `pri` highest/high/medium/low, `due` YYYY-MM-DD, `tags`, `blockedBy` [ids], `epic` bool, `parent` (epic id or 0), `space` work/personal/job, `forder`, `doneAt`. New id = `newTaskId()` = current time in ms (unique across devices, never reuses a deleted id); via SQL use `(extract(epoch from now())*1000)::bigint`. Visible keys (ML-3) are counted in `buildKeys`, not taken from the id. Deleting a task deletes its comments.
- Vacancy: `id`, `company`, `role`, `url`, `cat` A/B/C, `channel` hh/site/recruiter/hunter/referral/linkedin/habr/getmatch/tg/other, `applied`, `status` found/applied/contacted (Contacted by HR)/hr (HR passed)/interview_set/interview (done)/final_set/final (done)/offer/rejected/declined/noanswer; `maxStage` = index in that funnel (found 0 … offer 8), `statusAt`, `maxStage`, `contact`, `salary`, `salType` gross/net, `next`, `next_date`, `notes`, `created`.
- Company (Job Search → Company tracker): `id`, `name`, `type` mp/ecom/retail/deliv/fin, `url`, `checked` YYYY-MM-DD or '' (status is derived: '' never, ≤7 days ok, >7 due), `notes`, `ord` (tie-break order), `created`.
- Note (Feed): `id` ('n…'), `text` (the first line is the title, like Apple Notes), `at` (added, ms), `upd` (last edited, ms).
- `finance/schedule`: `loans` [{k, bank, name, term, rate, color, ink, short, logo, total}], `rows` [{d, pay:{k:amount}, mark:{k:"Х"}, inc, xl}] sorted by date (currently to 2027-03-31). `finance/params`: `daily` spend, `ov` {date, amount} = balance today, `hide`.
- Balance forecast: start at `ov`, each next day minus `daily`, minus payments, plus `inc`. To extend the schedule, append rows (one per day is not required; missing days are filled).

- `finance/project` (Financial → second sub-tab): `title` (sub-tab name), `hide`, `loans` [{k, own (person or company), bank, name, rate, total (thousands of ₽), color, ink, short, logo}] in display order, the same `own` side by side; `rows` [{d, pay:{k:amount}}] sorted by date. No income, spend or forecast. To extend it, append rows. The project's name and people stay in the data only: the repo is public.

## Tabs (order)
Focus, Daily, Work, Calendar, Feed | Personal, Job Search (Tasks / Vacancy tracker / Company tracker), Shopping, Financial (Personal / project schedule), Gym, Achievements. A thin separator between work and personal tabs.

## Design the user likes
- Apple-like "liquid glass": translucent blurred panels, rounded corners (header 26px, inner blocks concentric), soft gradients blue→purple (#0a84ff → #bf5af2) on primary buttons and accents.
- One theme for all tabs, chosen in Settings (Light / Dark / Auto = system): dark means `body.mood-evening` on every tab plus `html.th-dark`. Morning Daily keeps its warm look only in the light theme (dark theme: a dark dawn card). Use `light-dark()` so colors work in both; check new views in both themes.
- Small, muted secondary text; numbers with thin spaces (70 000), `₽`, thousands on the chart as "−42,8к".
- Subtle controls: barely visible ×/+ for Daily goals; destructive actions need a second click ("Delete?"). Save/Cancel/Delete in the sticky top-right of cards.
- Clock in the header: no card or border, the time centred over the date, same height as the header text, Inter 300; shimmering blue→purple text in both themes (lighter shades in dark), same as the tab title and tagline.
- The user checks details closely (alignment, centering, spacing): verify visually with a screenshot before saying it's done.
- Desktop first (~90% of use). Phone layout lives only in `<style id="mobile">` under `@media(max-width:600px)`; never change desktop styles for phone fixes.
- Loading: `makeStore` keeps a copy of all docs in localStorage (`tb-cache-<uid>`), shows it at once and retries the Supabase load with growing timeouts (the network to Supabase from Russia is flaky, especially on mobile).
- Daily quotes/jokes: `QUOTES`/`JOKES` arrays, picked by `dPick` (fixed shuffle by days since 2026-01-01; no repeats until the list is used up). Add new items to the end.

## Testing
Serve `index.html` from file:// in Playwright, route `**/supabase-js@2` to a mock that implements `createClient` → `auth.getSession/signInWithPassword/onAuthStateChange`, `from('docs').select().order().range()`, `upsert`, `delete().eq()`, `channel().on().subscribe()`, `storage.from().upload/remove`, keeping rows in `window.__rows`.

## Quick add (voice)
- One floating mic button `#qFab` (bottom-right, every tab except Focus) opens `#qveil`: textarea + live preview + Create. `#qHelpB` ("?") opens the cheat sheet `#qHelp`; the same text (`QA_HELP`) sits in the dialog under "What can I say?".
- Voice: Web Speech API (`webkitSpeechRecognition`, ru-RU) on desktop and Android. On iPhone/iPad it is not used at all (in the home-screen app it asks for the mic, then never returns text; WebKit bugs 225298, 321436): the card opens with the keyboard up and the hint points to the keyboard's 🎤 key.
- Parsing is local, no AI. `QA.any(text, qaCtx())` picks the target: note («заметка …», «запиши в заметки …»; on the Feed tab any phrase that isn't a purchase, task, vacancy, money or company check) → company check («проверил Озон») → vacancy («вакансия …», «откликнулся на вакансию …») → achievement («ачивка …», «получил ачивку …»; default on the Achievements tab) → money (needs an amount: «доход/зарплата/премия …» = income, «расход/потратил …» = expense, both added to that day's `inc` in finance/schedule; «баланс/остаток …» = today's balance in finance/params) → otherwise `QA.parse` (tasks / shopping).
- `QA.parse`: keywords for board, area (existing areas + ALIAS), epic, due, priority, who, status, focus, tags, description; leftover words become the title. Shopping: «купить …» or any phrase on the Shopping tab.

## Financial sub-tabs
- `#finSub` switches `finSub` ('me' | 'prj', remembered in `localStorage` `finSub`); it is shown only when `finance/project` exists. Personal = `renderFin()`, project = `renderPrj()` (Next 7 days + table, styles under `.prj`).
- Cell editing is shared: `finCommit()` works on `fin` or `prj` depending on `onPrj()`, `saveSched(true)` saves the project. Quick add and Focus → Money today use Personal only.
- In the Personal table header both the loan term (`.fterm`) and the total (`.ftot`) are edited on click. Term is text: a bare number is saved as «N мес.», other text as typed, empty = no change.

## Tables with a fixed first column (Vacancies, Financial)
- Do NOT use `position:sticky` on table cells: on iPhone the sticky cells are drawn on their own layer and row lines drift by half a pixel.
- Instead the first column is a separate table: `.vsplit > .vfix` (fixed, first column) + `.vscroll` (the rest, scrolls sideways).
  Vacancies build both halves in `vTable()`; Financial splits the rendered table in `finSplit()`.
- `vSyncRows()` (runs after every `render()`, on resize and font load) sets each row pair to the same whole-pixel height.
- No divider between the two halves on purpose: the user wants it to look like one whole table. Don't add a border/shadow there.

## Company logos
- `vacancies/*.logo` holds a path like `logos/<hh logo id>.png`; the files live in `logos/` in this repo (72×72 PNG).
- hh.ru blocks hot-linking its logo URLs for visitors without hh cookies, and api.hh.ru answers 403 to anonymous calls, so logos are saved into the repo instead of linking to hh.

## Pull to refresh (touch screens)
- Pull past ~183px and hold 0.45 s, or pull ~283px. Ignored on the tab bar and for sideways swipes.
- The page (body children that are not fixed) slides down via `.ptr-move` + `--ptr`; the `.ptr` pill shows progress / spinner / check.
- Refresh is soft: `db.refresh()` re-fetches all docs. A full `location.reload()` only when the HEAD ETag of index.html changed (new version); then `tb-reload` in localStorage brings back the same tab and the pulled look until data is in.

## Feed (notes)
- Two views, switch remembered in `localStorage` `tb-feed-view`: Feed (full text, newest edit first, links clickable) and Notes (cards: title + 4-line snippet).
- Every note shows "Added …" / "Edited …" (relative: just now, 12 min ago, today 14:05, yesterday, 3 days ago, 5 Nov). Not edited for 30+ days: the date turns amber.
- The bar and the composer (`#nIn`, ⌘/Ctrl+Enter or Post) are built once by `feedShell()`; `renderFeed()` only redraws `#nList`, so realtime updates never interrupt typing (important on iPhone: re-creating a focused field closes the keyboard).
- Tap a note → `#nveil` editor. Done, Esc or a tap outside saves if the text changed; an emptied note asks to be deleted; Delete asks to confirm (`askConfirm`; `.confveil` sits above other cards).

## Settings (link with a gear at the start of the footer, which always sits at the very bottom of the screen: `body` is a flex column, `.pfill` takes the free height, `--fullh` = window height in page px)
- `settings` = `{theme:'light'|'dark'|'system', lang:'en'|'ru', ticker:bool, tabs:{<tab>:false}}`, synced in `settings/ui` and cached in `localStorage` `tb-settings`; a tiny script in `<head>` sets `html.th-dark/th-light` before the first paint.
- Hidden tabs: `tabOn(k)`; a hidden tab keeps its data, at least one tab stays on. `setTab` falls back to the first visible tab.
- The quote strip can be dragged (pointer events; let go and the animation plays on). Turning it off stops a running quote.

## Russian interface
- The UI is written in English. With `lang:'ru'` a MutationObserver swaps interface text as it is drawn: exact strings in `I18N`, dynamic ones in `I18N_RX` (with `ruN` plurals). Attributes too: placeholder, title, aria-label, data-ph. User content is never touched unless it exactly equals an interface string.
- **Every new interface string needs a Russian entry in `I18N`** (or a pattern in `I18N_RX`). Dates use `LOC` ('ru-RU' / 'en-GB') instead of a fixed locale; Feed dates and "N days ago" are built in code. Changing the language reloads the page.
- Body is a flex column: a new top-level block with `margin:auto` must be in the `body>:where(…){width:100%}` list, otherwise it shrinks and gets centred (header and ticker must not be there).
- While the status bar (`#status`) is visible, `statusRoom()` sets `--stroom`: the page gets taller and the mic steps up, so the bar covers neither the footer nor the buttons.
- iPhone home-screen app: iOS 26+ reports `innerHeight` ~59px short when the page isn't taller than the window (WebKit 301108/301994), leaving a bare strip at the bottom. `--fullh` therefore uses `screen.height` there; don't size anything by `innerHeight`/`100dvh`.
- Outlines of cards, bars, tags, filters: `border:.5px solid var(--edge)` (thin white), no inset highlight line. Dashed borders only mean "empty / not yet" (add-tag button, locked achievements).

## Gym
- One doc per workout, `gym/<id>`: `day` chest/back/legs, `date`, `status` plan/active/done, `bw` (body weight), `note`, `started`/`finished` (ms), `from` (workout the plan was built from), `edited`, `demo`, `ex` [{id, name, `kind` main/base/acc, `unit` kg/pl (plates), `step`, `rest` (s), `warm` [{id,w,r,ok}], `sets` [{id, w, r = plan, aw, ar = actual (null = as planned), ok, at}], `rec` {c, fw, fr, …} = why the plan changed}].
- Sample data has `demo:true` (ids `demo-…`, plans built from it inherit the flag). To clear: `delete from public.docs where path like 'gym/%' and data->>'demo'='true'`.
- Finishing a workout builds the next plan for that day a week later (`gNext` → `gAdvance`, plain rules, no AI). Main/base: 10 → 8 → 6 → 4 reps with +`step` kg each time, then the cycle restarts half a step heavier. Finishers: +`step` in every set. A miss repeats the plan, under 3/4 of the volume = about 5% lighter, a second miss in a row = one rung back. When Claude changes a plan by SQL, set `edited:true`, otherwise correcting the source workout rebuilds it.
- Texts of this tab are written in both languages in the code with `G(en, ru)`, not in `I18N`.
- `renderGym()` does not redraw while a field is focused or a finger is down (`gDirty`), otherwise clicks and the phone keyboard are lost; actions call `renderGym(true)`.
- Rest timer `#gRest`: end time in `localStorage` `tb-gym-rest`, screen kept awake while it runs. Progress: weight and reps on one axis, estimated max (Epley) on the same axis, body weight in a separate strip below (never a second axis).
- No task counters in the header (same header on every tab: title, tagline, clock). Overdue / blocked are chips at the right of the tag row (`#flags`, state `flag`): counted within the chosen tag and search, tap filters the board.

## Picked by Claude (bottom of the Vacancy tracker)
- `picks/<id>` (id = `hh_<vacancy number>`): `id`, `company`, `role`, `url`, `level` (level and format), `fit` (why it suits him), `risk`, `added` YYYY-MM-DD, `rank` (order within one search, 1 = best); optional `logo` (`logos/…png`), `liked` true (from his hh favourites), `cat` A/B/C (default B), `channel` (default hh). Texts in Russian.
- To add a new search: insert docs that don't exist yet (`on conflict do nothing`). Never overwrite or delete existing ones: `state:'moved'` (went to Applied) and `state:'hidden'` (not interested) are how a vacancy is kept from coming back. Picks whose hh number is already in `vacancies` are not shown.
