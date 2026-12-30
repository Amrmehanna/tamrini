# Tamrini (تمريني) - project rules

Personal gym web app for one user, Amr. Arabic, RTL, used daily from an iPhone home-screen icon. It is LIVE and already holds his training history. Continue this codebase. Never start over, never scaffold a new project, never move it to a framework unless he explicitly asks.

- Live: https://amrmehanna.github.io/tamrini/
- Repo: https://github.com/Amrmehanna/tamrini (PUBLIC)
- State at handoff (30 Dec 2026): commit `4b68e32`, service worker cache `tamrini-8`, `main` and `gh-pages` identical.

## How to work with Amr
- Reply in simple Egyptian Arabic, short, no jargon. He is a product / UI UX designer: he judges clarity, hierarchy and spacing.
- Make the change he asked for and nothing beyond it. Suggest extra features in one line and wait for his OK.
- After each change tell him: what changed, where to find it, and what you did not test.
- Do not deploy a change that failed any check below.

## Rules that must never break
1. **His data lives only in the phone's localStorage**, on the origin `https://amrmehanna.github.io`. No server, no copy anywhere else. So never:
   - rename the repo, change the URL, or add a custom domain without a backup-and-restore plan he agreed to;
   - rename, clear or change the shape of `tm-s`, `tm-q`, `tm-f` without a migration that keeps old data;
   - call `localStorage.clear()`. Other sites of his may share this origin.
2. New stored fields must be optional, with a default when missing. Old collections stay, even if the UI no longer shows them (`prot` is one).
3. **No personal data in this repo**: no measurements, backups, InBody files, health notes or customer numbers. It is public. His private notes are in a separate folder outside the repo.
4. Single file, vanilla HTML/CSS/JS, no build step, no dependencies. `index.html` in this repo IS the source; edit it directly.
5. Escape anything user-entered with `esc()` before it goes into HTML.
6. Medical safety: do not remove the "ask a doctor" notes, the pain questions, or the `risky()` gate. No food or exercise content that pushes through pain.

## Files
| File | Role |
|---|---|
| `index.html` | the whole app: CSS, markup, script |
| `sw.js` | offline cache. `C` = cache name, `F` = list of cached files |
| `manifest.webmanifest`, `icon-*.png` | install on the home screen |
| `img/<exercise>-0.jpg`, `-1.jpg` | start / end photo, alternated by CSS as a "moving" demo. From Free Exercise DB (public domain). `plank` has only `-1` |
| `.nojekyll` | needed by GitHub Pages |

## Run locally
`python3 -m http.server 8000` in the repo folder, then open http://localhost:8000 at 390 px width. Local storage there is separate from the phone, so it starts empty; that is expected. To test with real-looking data, make fake data; do not ask for his.

## Deploy
Pages serves the `gh-pages` branch. Keep both branches identical.
1. In `sw.js` raise the cache name by one (`tamrini-8` -> `tamrini-9`) on every release. If you add or remove an image, update the `F` list too, because one missing file makes the whole cache install fail.
2. Commit, then:
```
git pull --ff-only origin main
git push origin HEAD:main
git push origin HEAD:gh-pages
```
3. Wait for the Pages run to succeed (repo > Actions), then open the live URL and confirm the change.
4. He closes and reopens the app to get it. He never needs to re-add the icon. HTML is network-first, images are cache-first.

Never force-push. Ask him before the first deploy.

## Checks before every deploy
- Extract the script and run `node --check` on it. Nested backticks and `${}` have broken the page before.
- No console errors on: النهارده, الخطة, تقاريري (both tabs: تمريني, جسمي), settings, and a full workout from start to finish.
- No horizontal scroll at 390 px. Light and dark mode both readable.
- Upgrade test: open the previous version with fake data in `tm-s`, swap in the new version, reload, and confirm every collection is unchanged.
- Backup then restore gives identical data.

## Design
- Very simple: one step at a time, little text. His first feedback was "too much text, too big, confusing". When in doubt, remove.
- Font Tajawal. RTL. Latin digits (`ar-EG-u-nu-latn`). Wrap numbers or ranges that flip in `<span class="n">`.
- White screens with weight-plate colours per stage through `[data-st]`: 0 yellow, 1 blue, 2 red (`--c`, `--on`, `--mark`). Other tokens: `--bg --soft --line --ink --dim`.
- Touch targets 44 px or more; inputs at 16 px so iOS does not zoom.
- Destructive actions show a toast with «رجّع» (undo), not a confirm dialog.
- He will not log things by hand. Prefer automatic counting.

## Code map (sections are marked `// ---------- name ----------`)
- **Data**: `EX` exercises (`ar,en,eq,s` steps, `x` common mistake, `t` type, `inc` weight step, `hand`, `leg`, `yt` YouTube id), `ALT` swaps, `BAD` exercises to hide per pain area, `SWAP` automatic replacements per pain area, `LEN`, `ST`, `PLAN[stage][day]`, `SC` sets and reps `[type][stage][week]`, `RS` rest seconds, `W0` first weights, `RUN` cardio, `MU` muscle groups, `IB` InBody fields `[label, unit, min, max]`.
- **التخزين**: `S` (state), `put(collection, id, value|null)` is the ONLY way to write, `cfg()` / `setC({...})` settings, `live()` / `setL()` the workout in progress. The `window.claude`, `db`, `sample` and `report()` code is left from an earlier hosted version and does nothing on GitHub Pages.
- **حسابات**: dates `dk()` today as YYYY-MM-DD local, `pd()`, `addD(n)`, `gap()`, `nice()`; never use `toISOString()` for dates (time-zone bug). `sug()` next weight, `plan()`, `sc()`, `run()`, `segs()`.
- **النهارده**: `vToday()`, `week()` weekly strip (Saturday to Friday, a rest day between sessions), `tip()` one tip per day, `hints()`.
- **الخطة** `vPlan()`. **التقارير** `vRep()`: `vT()` training, `vB()` body (weight, InBody, protein example, supplements).
- **النوافذ**: `sheet(title, html, id)` bottom sheets. **التمرين خطوة خطوة**: `player()`, `tick()` timers.
- **الأحداث**: one click handler; buttons carry `data-a="name"` and call `A[name](button)`.

## Stored data (`tm-s`)
| Collection | Key -> value |
|---|---|
| `sessions` | `s<ts>` -> `{ts,date,d (0-2),stage,w,light,ex:{id:[{w,r}]},run (min),rn,sp,br (1-3),min,feel}` |
| `creatine` | date -> `{g}`. Old manual ticks; now only gives the default start date |
| `dose` | date -> `{cr,wh}` scoops, only for days that differ from the default |
| `supps` | date -> `{itemId:1}` other supplements |
| `inbody` | id -> `{date,ts,src,<IB keys>,rg,extra:[{k,v}]}` |
| `weight` | date -> `{kg}` |
| `prot` | date -> `{l:[[name,grams]]}`. No longer in the UI, kept |
| `state/settings` | `stage,from,ext,pain[],okd,items[],tub,whT,opened,ph,op,pg,bk,pwa,keep1` |
| `state/live` | workout in progress |

Supplement counting: `ph = {cr:[{from,n}], wh:[{from,n}]}`; each entry means "n scoops a day from this date", `n:0` = stopped. Creatine is on by default from the first tick, else the first session. Creatine 5 g a scoop, whey 25 g protein a scoop. `op` = date the current tub was opened. Protein goal `pg`, default 165.

A new collection must be added to `COL` and validated in `restore()`.

## Programme logic
- Full body, 3 days a week, 3 stages: تجهيز 6 sessions (2 weeks), بناء 12 (4 weeks, 4th week light), تقوية 12. He confirms before moving to the next stage.
- Progression: when all reps are done in all sets and the session was not "صعب", the next weight goes up one `inc`. After more than 14 days off, 85%.
- Stage progress counts sessions after `settings.from`, minus `ext`.

## Monthly InBody
Each month he sends a photo of the result sheet in chat. Produce `inbody-YYYY-MM-DD.json` for him to upload in the app (تقاريري > جسمي > ارفع ملف الإنبادي). It adds a reading, never deletes old ones; the same date updates that reading. Comparison is only between readings with the same `src`.
```
{"app":"tamrini-inbody","v":1,"src":"device name","readings":[
 {"date":"2027-01-01","w":80,"pbf":15,"mm":60,"rg":{"pbf":[10,20]},"extra":[["label","value"]]}]}
```
- Keys are those of `IB`. Use the measured value, not the normal range (ranges go in `rg`). Lines with no key go in `extra`.
- `smm` only when the sheet says skeletal muscle; general muscle mass is `mm`. Belly fat level is `vfl`.
- Never guess an unclear number: leave it out and tell him. Never include his name or customer number. Never save this file inside the repo.

## Ideas offered, not approved
Compare with last month + monthly muscle/fat chart; cloud sync; weekly waist; monthly photos; a temporary "no legs, no running" mode while injured. Do not start any without his OK.
