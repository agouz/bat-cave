# The Bat Cave

Personal apps for one user (owner GitHub login `agouz`). Static single-file PWAs on GitHub Pages, backed by one shared Supabase project (`kkdwsbbvgvklxqqumcdw`, ap-southeast-2). Live at https://agouz.github.io/bat-cave/

## Hard rules
- **Never put secrets in this repo.** It is public. No tokens, service_role keys, passwords or personal data in any file, commit message or issue. The Supabase anon key in the HTML is public by design.
- **Data lives in Supabase, not in the HTML.** Pages hold only layout, styling and images. Anything personal or editable goes in a table.
- **Security is Row Level Security.** Every table has one owner-only policy for `authenticated` (`auth.uid() = <owner uid>`). No anon policies. Never gate on `user_metadata`. Never disable RLS or touch existing tables without being asked.
- **Login is GitHub OAuth, owner only.** The session is stored in localStorage on `agouz.github.io`, so all pages under `/bat-cave/` share one sign-in. Pages must not hold data for signed-out visitors.
- Only `https://` links are allowed from the hub (`safeUrl()`).

## Stack and conventions
- Each app is one `index.html`: inline CSS and JS, no build step. supabase-js is loaded from a CDN, pinned to `@2.45.4` (UMD).
- Close every `<script>` tag. An unterminated script at end of file does not run on GitHub Pages.
- Defer init in the auth callback with `setTimeout`, or supabase-js deadlocks.
- OAuth `redirectTo` is `location.origin + location.pathname`. Supabase Redirect URLs must include `https://agouz.github.io/bat-cave/**`.
- Every app has a full-width **Back** button back to the hub, styled like the hub's.
- Mobile first (about 390px wide), safe-area insets, 44px minimum touch targets, dark theme in the hub.

## Apps

### Hub (`/index.html`)
Login page and launcher. Tengwar "one app to rule them all" (SVG outlines), original bat emblem, Home screen is one flat grid of every app (2 columns on phone, 3–4 wider), no drill-down. Apps come from the `cave_links` table (`parent_id`, `label`, `subtitle`, `icon`, `url`, `sort_order`): every row with an `https` url is an app; rows without a url are only groups for ordering. An app's category is its `category` column (text, max 24 chars; current: Travel, Collections, Health, Leisure, Money), else its parent group's label ("Others" counts as none). Each category gets its own accent colour. Category tags and filter chips appear only once there are 2+ categories; a search box appears at 9+ apps (`SEARCH_AT`). The last-opened app (localStorage `cave_recent`, per device) shows as a full-width hero tile. Old `#/id` links land on home. Add an app by inserting a row with `label`, `subtitle`, `icon`, `url`, `category`, `sort_order`, and add an icon to the `ICONS` map in the hub if it needs a new one. The hub is built from a template with the anon key and the Tengwar path injected, so edit the built file carefully.

### Trips (`/trips/`)
Americas trip dashboard: itinerary legs with a map, bookings, flight details, packing list, prep tasks, health, visas and other notes, and lessons. Tables: `trip_legs`, `trip_bookings`, `trip_flight_details`, `trip_packing_items`, `trip_prep_tasks`, `trip_info` (health, visas and other pages), `trip_lessons`. Country background images and offline map data are bundled in the folder.

### Stickers (`/stickers/`)
Panini sticker album tracker with several albums (FIFA World Cup 2026, Batman 80th Anniversary, Justice League, World of Batman, Batman: The Animated Series). An album picker, then Overview, Collection and Duplicates tabs. Tables: `stickers`, `countries`, `batman_stickers` and per-album tables, with a `duplicate_count` field. It calls the REST API directly with the signed-in token.

### Training (`/training/`)
Full body machine session guide, always-dark gym-neon look (red/orange accent `--accent`/`--accent-2`, volt green `--win` for done; styling lives in the last `<style>` block, the "flash layer"): warm-up plus exercise groups with form cues, diagrams and video links. Tapping an exercise opens a sheet to log weight (kg) and reps. Each save inserts a new row, never overwriting. The sheet shows a strength-growth chart (each day's best set scored as estimated 1-rep max, kg × (1 + reps/30), plotted as % vs the first day shown, animated on open: line draws in, area rises, dots pop, last point pulses green, % counts up; so both weight and rep increases count, weight more), history grouped by day with sets and % change vs the previous day, a PB badge (best score), and two-tap delete. Table: `training_log` (`exercise_key` is a slug of the exercise name, `weight_kg`, `reps`, `logged_on` in Sydney time). All groups start collapsed on open; session rules are folded into a "Session rules" toggle. Navigation: sticky jump bar of muscle-group chips (one group open at a time, with per-group done counts), a Today strip (exercises/sets done today, progress bar, "Next up" button to the first exercise not done today), and each card shows its last set and a ✓ badge when logged today. The log sheet shows the exercise's targets (sets, rep range, RIR, rest) and a hint from the last set vs the rep range (top hit → add weight, under → keep/lighter, in range → +1 rep). Its header has a mini animated diagram (tap to enlarge) and the muscle group · target. Navigation inside the sheet: prev/next, swipe left/right, and a "jump" pill / grid button that opens a picker of every exercise as mini diagrams grouped by muscle (current ringed, done ticked). It has a rest timer (the exercise's rest time) that starts after each saved set. All logs are loaded once on open (`limit 5000`) for these summaries; the sheet still loads its own history. Stats page (`#stats`, full-screen overlay opened from "Your stats" in the Today box; browser back closes it): totals with count-up, total kg lifted with a fun equivalent, sessions per weekday, time of day, muscle split donut (sets per group), top 5 gains by strength score with sparklines, 12-week heatmap, fun facts (PBs, average session length, favourite, never/least-recently logged). All computed client-side from the loaded logs; no extra tables. The exercise list (`G`) and warm-up (`W`) are content: don't change them unless asked. Renaming an exercise detaches its history.

### Watch List (`/watchlist/`)
To-do list of movies and TV shows to watch. Type in the search box for autocomplete suggestions, tap one for details, then add it to the list. Drag the handle to reorder, tap × twice to remove. Tick a title to move it to a collapsed Watched section (`watched_at`); each title has an optional "who suggested it" note (`note`); the detail sheet shows where to watch in Australia (stream, rent, buy). Table: `watchlist` (`tmdb_id`, `media_type`, `title`, `year`, `poster_path`, `overview`, `rating`, `position`, `watched_at`, `note`). Search and details come from TMDB through the owner-only Supabase Edge Function `tmdb`, which reads the TMDB key from Supabase Vault (secret `TMDB_API_KEY`, via the service-role-only `get_tmdb_key()` function), so the key never appears in the page. Uses SortableJS (cdnjs, pinned) for dragging. TMDB and JustWatch attribution must stay in the footer.

### SMSF (`/smsf/`)
Read-only viewer for the SMSF assistant's weekly digests and document summaries. Weeks list (latest week highlighted, history below) → week view with Digest and Summaries tabs and older/newer arrows. Tables: `smsf_digests` (`digest_date` unique, `week_start` = Monday, `format` `html` or `md`, `body`, headline and counts) and `smsf_summaries` (`doc_date`, `week_start`, `doc_type`, `title`, `body_md`, `dropbox_path`). HTML digests render in a sandboxed iframe (no scripts); markdown is rendered with marked + DOMPurify (cdnjs, pinned). Rows are written by the local SMSF agent (`~/workspace/smsf-agent`, `scripts/app_sync_sql.py` → Supabase MCP `execute_sql`), never from the page. Keep personal details out of this file; they live only in the tables.

## Working here
- Test headless (Playwright) with a seeded session and stubbed `/auth/v1/user` and `/rest/v1/*`.
- Commit to `main`. Pages redeploys in about a minute. Before reporting a change as live, confirm it on the real site.
