# Roadmap

Kept by the product review (one PM cycle per run). Every item ties to one of three
outcomes: **practise better**, **practise more**, or **easier setup**. Effort is S
(an evening), M (a few days), L (a week or more). Owner decision 2026-10-29:
the review builds bigger items from the plan below, one at a time, without asking; it
still asks before stored-data changes, costs, data leaving the owner's devices, or the Pi.

Last review: 2026-11-05 (built: practice reminder rule in Python with the nudge.json vector (5291cf6); Swift port of reminders and clean plays plus privacy copy on branch review/2026-11-05). Earlier: 2026-10-31 (built: falling-notes video export from the session page (#20);
iPhone keep-recording fix (#26); first iOS design canvas (#1); skills, essentials,
monetization and ASO drafts in pianotrack-ios). Previous: 2026-10-30, 2026-10-29, 2026-10-28, 2026-10-27, 2026-10-26 (every recording of a piece, welcome back), 2026-10-25 (Pieces added incrementally, Today invite line), 2026-10-24 (piano-room look step 1, "then → now" per piece), 2026-10-23,
2026-10-22 (app target added), 2026-10-21 (first run).

**Plan to the iOS beta (2026-10-29, owner asked "when do we start the iOS app"):**
[Pianotrack product roadmap](https://claude.ai/artifact/BN3TbtzjJLjZEarAkzffvL). Two
tracks from 30 Oct: iOS (1 Swift engine passing tests/vectors, 2 capture test app with
the locked-screen check, 3 first real app, 4 Pi sync, 5 Pieces and replay, 6 TestFlight
beta about 10 Jan 2027; Swift builds run on the owner's Mac, Xcode 26.5) and Pi/web
(pieces drift fix, merge and split pieces, score check step 1). Owner said yes (2026-10-29).

## Now

At most three. Proposed 2026-10-23; nothing is built until the owner says go.

### 1. Pieces stop absorbing other music (pieces, S, engine) · next to build

Finding 2026-10-29 (truth log on the simulator): after 120 days the Ode to Joy group
holds 300 Ode plays, 217 sight-reading and 87 scale segments, because a settled piece's
core keeps every n-gram heard twice, and a big group collects enough slips to match any
stepwise melody. Matcher wrong-rate grows from 1.3% at 30 days to 9–12% at 120 days, and
those foreign segments make most of the "stumbles with no cause". Fix: core n-grams must
be heard in 3% of a piece's plays (and twice). Measured: wrong ≤ 2.7% on seeds 1–5 at 120
days (right ≥ 96.8%), stumbles with no cause 56% → 35%, vectors unchanged. Then a 5-interval
gap key (35% → 27%) and a 120-day gate in `pieces --check`. Changes grouping of real
history (names follow the music), so it ships with a before/after check on the Pi's data.

2026-10-30: built and **held back**. `--check` confirmed the numbers (wrong at 120 days
6.9–11.8% → 1.6–2.7%), but on the 120-day demo the dashboard went from 7 pieces to 21:
a scale split into two groups (48 + 47 plays) and 14 small groups of 3–5 plays appeared.
`--check` counts wrong assignments, not splits, so the gate missed it. A share of all
plays also drops a rarely played section (an ending heard 5 times in 200 plays) out of
its own piece's core. Next try: the share counted per section or only for n-grams far
from the core, plus a split metric in `--check` (pieces shown per real piece ≤ 1.2).

### 2. Does phone-only capture work? A 10-minute check (app path, no code)

**Problem.** The native iOS app only replaces the Pi if the iPhone keeps receiving
MIDI with the screen locked. Apple gives no MIDI background mode: a suspended app
gets no MIDI (Apple developer forum, July 2026). Yet *Piano Tracker* (iOS, free,
2025) says it tracks "with the screen off or in the background". Checking that costs
nothing and decides the capture design below.

Owner, 2026-10-23: *Piano Tracker* is not in the Turkish App Store, so this check
can't be done that way. Alternative: the review can test it with our own small
test app later (milestone 4), or try *DigitalPianoMIDITimer* if it is available in
Turkey.

**Original check.** Install the free *Piano Tracker* app, pair the FP-30X
over Bluetooth inside the app, lock the phone, play 10 minutes, unlock: did it count
10 minutes? Then once more after leaving the phone untouched for an hour first.

**How we'll know.** Yes → phone-only capture is realistic (design for it). No →
the app needs the always-on box (App target, capture option B).

### 3. Pieces trial: watch it on real practice (practice insight) · in trial

Step 1 (matcher) and step 2 (Pieces card, naming, Listen) shipped and deployed
2026-10-21; spec in git history (roadmap as of 3c78ef1). Open question: does the
Chopin A minor waltz stay **one** piece across several days of real practice, and do
left-hand-alone stretches show up as separate pieces? Needs a look at the Pi's real
data (owner's go-ahead) or the owner's own check. Graduates from "trial" when the
owner confirms the grouping after about two weeks. Pieces is also the clearest
difference from the competing apps found on 2026-10-23 (see App target).

## Next

1. **Streak-at-risk nudge to the phone** (habit, S–M). Problem: the streak breaks
   on evenings you simply forget. A notification at a chosen time ("12 min to
   your goal, streak 9 days") when today is short. Needs a push channel: ntfy
   (one HTTP POST, stdlib only) is easiest but sends the message text through a
   third-party server unless self-hosted. *Owner decision needed.*
2. ~~**Loop a passage in the replay**~~ Done 2026-10-29 (Loop, ±5 s, Space).
3. **Ignore accompaniment and split channels** (setup / data quality, S).
   Problem: notes from every MIDI channel count, so rhythm or song playback sent
   over MIDI inflates practice. Add a channel filter setting (default: all) and
   count song-playback channels separately.
4. **Pedal held before the first note** (bug, S). Problem: pedal events are only
   recorded once a session is open, so a pedal pressed just before the first
   note is lost and sustain share reads low. Remember the last pedal state and
   write it at session start.
5. **Merge and split pieces** (pieces, M; owner idea 2026-10-26). Problem: the
   matcher sometimes keeps one piece as two (or joins two). "Merge" on a piece joins
   it with another; "Split" separates a play or a group back out. Stored as user
   corrections next to piece names (a new table, so a migration and the owner's go
   on the data change); recordings untouched, the matcher re-applies the
   corrections after every regroup. Carries over to the iOS app.
6. **Share cards for social media** (motivation, M; owner idea 2026-10-26). A
   good-looking image of a week (the octave), a streak, or a piece's "then → now",
   made on the device (canvas to PNG) and shared through the phone's share sheet. Nothing
   leaves the Pi unless the owner shares it. Needs design work first (design lead).
   2026-10-28: the **week card** is designed and prototyped on branch
   `claude/project-thread-dujwl9` (not on main or the Pi): `/recap` page and
   `GET /api/recap`, Post and Story sizes, Ivory and Rosewood, piece names optional.
   Waiting for the owner's go to merge and deploy; streak and "then → now" cards later.
7. **Check playing against the score, step 1: score file** (pieces, M; owner idea
   2026-10-26, "killer feature"; owner said "add it" 2026-10-26). Problem: Pieces
   knows *what* you played but not whether the notes were right. Attach a MusicXML
   (`.xml`/`.mxl`, read with stdlib xml.etree + zipfile) or `.mid` file to a piece;
   every play of that piece is aligned note by note (edit distance over pitches,
   chords as sets, jumps back allowed for restarts) and the piece shows accuracy
   over time and its trouble bars. Counted kindly: a wrong note fixed at once is
   "fixed", hands-alone plays judged on that hand, partial plays on the bars played,
   pedal/dynamics ignored; notes first, rhythm later. Places where your consistent
   playing (the piece's core n-grams) disagrees with the score show as "score or
   you?", not mistakes. Raw replay, `.mid` and `.csv` untouched; score stored next to
   the piece name; engine vectors for the iOS port. Acceptance: on `simulate.py
   --beginner` at least 90% of injected wrong/missed notes found and under 5% of
   correct notes flagged; owner tries it on the Chopin A minor waltz.
   Later steps, decided after step 1: find a score by name (small public-domain
   list, candidates shown with opening notes, S–M), then photo via hosted OMR from
   the iOS app with a listen-and-confirm step (M–L; best OMR still misreads about
   1 symbol in 5 on real scans). Research:
   [Score check research](https://claude.ai/artifact/N3eacvxdqMVHEuWRiNaYGC).
8. **Choose the product name** (business, S). "pianotrack" sits next to the App
   Store's *Piano Tracker* and *PianoTrax*; a distinctive name is needed before any
   public launch or trademark filing. *Owner decision.*
9. **Export falling notes as a video** (replay / sharing, S–M; owner idea 2026-10-27).
   Problem: the owner films their hands and wants the falling notes in the same
   video, Synthesia-style. Proposal, prototyped on demo data 2026-10-27 (branch
   `claude/project-thread-e35a4t`, `static/videoexport.js`; sample clips in project
   files `video-export/`):
   - **Where it renders:** in the browser that asks (Mac or iPhone), never on the Pi.
     The Pi only serves the notes, as for the replay; no ffmpeg, still stdlib only.
   - **Format:** MP4 (H.264 + AAC), which Safari and Chrome record natively
     (MediaRecorder) and Photos, iMovie, CapCut and Final Cut open directly. 30 fps,
     1080 px on the short side; a 30 s clip is about 1.5 MB.
   - **Looks:** *Overlay* (default): flat top-down notes over all 88 keys on chroma
     green, so an editor keys it out and stretches it to the width of the real keyboard
     filmed from above; *Overlay on black* for "screen" blend mode; *3D view*, today's
     falling notes as a clip on its own (split screen or picture-in-picture). Shapes
     16:9 and 9:16; keys "all 88" (lines up with a full-keyboard shot) or "keys used"
     (bigger notes in portrait). True transparency works too (WebM with alpha, checked
     in the prototype) but iPhone editors can't open WebM, so it is a desktop extra.
   - **Sound:** the sampled piano is in the file, so editors that sync by waveform
     can line it up with the camera's sound; mute it in the final edit.
   - **Timing:** pauses are never skipped in an export (it must match camera time).
     The clip starts 1.5 s before the first chosen note, and its file name carries
     the Pi's clock time of that moment (`pianotrack-2026-10-27_21-14-05.3.mp4`) to
     match the phone video's time; the final nudge is by the first note.
   - **Range:** whole session, or from the replay's current position (later the
     A–B loop of Next 2), capped at 10 minutes.

   Step 2 (M), after the owner tries step 1: **Line up with my video**: choose the
   phone video in the page; the browser finds note onsets in its sound and matches
   them to the recorded notes (to about 10 ms), then exports exactly the camera's span.
   Nothing is uploaded. Same step: **frame-exact rendering** with WebCodecs (faster
   than real time, no dropped frames) plus a small in-house MP4 writer. The prototype
   records in real time: the 2D overlay held 30 fps but the 3D view dropped to about
   7 fps on a slow machine, and the screen has to stay on while it records.
   Acceptance (step 1): a 60 s clip from a real session plays in iPhone Photos,
   imports into CapCut and iMovie, the green keys out cleanly, each note reaches the
   line when its sound plays (within one frame), and the Pi does no extra work.
   *Owner questions:* which editor (decides green vs transparency), camera from
   above or from the side, portrait or landscape.

## Later

- **Browser mode (Web MIDI)**: same dashboard, capture from a Chrome/Edge tab, no
  Pi. First step toward a product others can try (see the
  [Pianotrack beyond the Pi](https://claude.ai/artifact/3tuwsgPuDxTURj3R45KrAs) analysis).
- **Teacher/parent share link**: read-only weekly view for a teacher.
- **Summary scales with history**: `/api/summary` recomputes over 400 days of
  sessions on every load; cache daily totals before it gets slow on the Pi.
- **Repeated passage drill view**: once Pieces exist, show the bars you repeat
  most (where you get stuck) and whether they're getting steadier.
- **Android app / plug-in box / pricing**: see App target; hardware only after preorders.
- **Bluetooth MIDI and other ALSA sequencer sources** (setup, L). Problem: the collector only reads raw USB MIDI, so the FP-30X's own Bluetooth, a second instrument, or software ports can't be tracked. Needs reading `/dev/snd/seq` with stdlib ioctls.
- **Per-piece goals**: "Waltz at 120 bpm, steady 60" with a progress bar, once the
  Pieces trial graduates.

## Sections

From 2026-10-24 the daily review runs one agent per section plus a design lead in
parallel (owner request 2026-10-23); the PM picks what to build. Each agent's focus for
the next review is set here at the end of every review.

Ideas found 2026-11-04, evening review (best first; S = an evening). The owner uses only the iOS
app (iPhone and iPad) since 2 Nov; the backlog is the board in kiracih/pianotrack-ios (docs/BOARD.md there).

| Section | Ideas waiting (impact, effort) |
|---|---|
| Capture & setup | First-run bugs and sample reachable (#68, high, S); iPhone and iPad compete for the piano's one Bluetooth link (#62, high, M); a "Connection check" row in Settings (med, S) |
| Today & habits | #3 app side: provisional ask after the first real session, rolling 3 one-shot notifications, Settings → Reminders (high, S); one reminder per person across devices (KV store, med, S); "Today counts" tick for a short day (in the #4 canvas, med, S); rest passes into Python (med, S) |
| Pieces | Stable keys refined (#50, high, M: bucket key = earliest first play or `n:<nameKey>`, keep the key in vectors); renames stamp every matching name under sync (in #61, S); `nameKey` in Python (low, S) |
| Practice insight | Clean plays ported to Swift on review/2026-11-05; Insights card first in Insights, "3 of 9 clean", 3 empty states (#63, high, S); "then and now" on the piece page (high, S–M, canvas first) |
| Replay & session detail | iPad wide layout, time index instead of a per-frame filter, Loop (#64, high, S–M); shared `NoteFrame` render core for #27 (high, M) |
| Trust & access | Sync reconcile pass (#61, high, S–M); "Not my practice" and a pause switch with sync tombstones (#65, med-high, M); export v1 (#13) |
| Design (lead) | Rename sweep built on branch review/2026-11-04-plink; flat icon pass (no gradient, dark rim) proposed, the owner just picked the icon, so it waits; voice rule: Plink speaks first person, system copy says "Plink" |
| Essentials | MetricKit crash inbox (#49, high, S); day-one checklist for the paid program (dSYMs, Organizer, TestFlight "What to Test") (med, S) |
| Monetization | Sync stays free (recommended, #9); StoreKit 2 skeleton with a local `.storekit` file, nothing gated (high, M, waits for the owner's go); 3 Turkey pricing options for the owner |
| ASO | Metadata v1 en-US/tr/en-GB drafted on #10; 6-frame storyboard at 1320×2868 and 2064×2752; Turkish caption overlays (owner checks) |
| App review | Reviewer demo is DEBUG-only (high, fixed by #4's sample practice); `remote-notification` only with sync on; name and icon rows added (branch review/2026-11-04-plink) |

| Section | Covers | Next review's focus |
|---|---|---|
| Capture & setup | collector, devices, sessions, Bluetooth, install, onboarding, Pi-free capture | #68 first-run fixes; #62 per-device "Record Bluetooth on this device" |
| Today & habits | ring, streak, week, calendar, goals, reminders | #3 notification scheduling in the app |
| Pieces | matcher, Pieces card, per-piece progress, naming | #50 stable keys in Python, then Swift |
| Practice insight | trends, session metrics, zones, dynamics, key map | #63 Insights card (engine port done on the branch) |
| Replay & session detail | player, keyboard, downloads, session page | #64 time index and iPad layout |
| Trust & access | backups, privacy, reliability | #61 sync reconcile pass with unit tests |
| Design (lead) | identity, layout, type, colour, motion, copy | Owner feedback on the first-run canvas; Insights clean-plays card |
| Essentials | analytics, notifications, onboarding, crashes, permissions | #49 MetricKit crash inbox |
| Monetization | packages, prices, trials, StoreKit | StoreKit skeleton spec once the owner answers #9 |
| ASO | name, listing, keywords, screenshots | Full-size simulator screenshots for the storyboard |
| App review | Review Guidelines, HIG, privacy | Review notes text and the locked-recording video script |

## App target

The end goal is a (probably mobile) app: sit down, play, and the phone shows what
you practised and whether it is getting better, with no Pi to build. The Pi stays as
the open-source, always-on option and becomes a "hub" the app can sync from.
Reviewed every run; changes are dated.

### Features the app needs (2026-10-22)

Must have for a first public version:
- **Automatic capture** from Bluetooth MIDI (most current digital pianos) and USB
  MIDI (Android OTG). On iOS, plan on "keep the app open on the music stand"
  (no Web MIDI in Safari; background MIDI only with an audio session).
- **Today**: goal ring, streak, weekly target, today's pieces vs last time.
- **Pieces**: automatic grouping, naming, tempo and steadiness over time.
- **Session replay** with piano sound and keyboard, `.mid` export.
- **Reminders**: streak at risk, weekly summary (native push, no third party).
- **Local-first data** with backup/export and restore; no account needed to start.
- **Onboarding**: pair the piano in under a minute, choose a daily goal, done.

2026-10-27: the two 3D views (key map, falling notes) are web-only for now; on iOS they
map to SceneKit or RealityKit, and the octave, ring and charts stay 2D so they port to
SwiftUI and widgets as they are. Session uid + device id (Capture) is the first step
of Pi-to-app sync and needs the owner's go (schema v2).

Later / paid tier:
- Teacher or parent share link (read-only weekly view) and teacher plan.
- Pi hub sync (the always-on recorder at home feeds the phone).
- Several instruments and family profiles; channel filter for arranger keyboards.
- Repeated-passage drill view; per-piece goals.

### What's already on the market (checked 2026-10-23)

Automatic practice timers from MIDI now exist on iOS, so "automatic minutes and
streaks" alone is no longer unique:
- **Piano Tracker** (iOS, free, since March 2025): counts active playing time from
  USB or Bluetooth MIDI, pauses on silence, streaks, daily goal, consistency, notes
  per day; says it works with the screen off. No pieces, no replay found.
- **DigitalPianoMIDITimer** (iOS 26+, 2026, free + $9.99/yr): starts on play,
  pauses on silence, saves each session as MIDI with playback, weekly/monthly
  charts, streaks, "piece rankings" (from names you give the logs), iCloud.
- **Yamaha Piano Diary**: older iPad recorder/diary, manual start.
  **LevelUp Piano**: gamified lessons over MIDI, not a tracker.
  Roland's diaries are discontinued (2026-10-20 scan).

Not found anywhere: **pieces recognised from the notes alone** (with a beginner's
mistakes) and their tempo and steadiness over weeks, the 88-key map over time,
**always-on capture without the phone**, and replay with a piano sound in the
dashboard. That is where the app has to win; the basic timer is table stakes.

### Capture without the Pi (owner question 2026-10-22)

| Option | Always on? | Setup for the user | Cost | Effort for us |
|---|---|---|---|---|
| A. iPhone itself over the piano's Bluetooth | Only while the app may run: in front, or kept awake by a background audio session (App Review may refuse it if the app makes no sound) or iOS 26's continued-processing task started by a tap | Pair once, keep phone near the piano | none | part of the app |
| B. USB-stick-size box: ESP32-S3 (e.g. LilyGO T-Dongle-S3) as USB host on the piano, stores notes in its flash and syncs to the phone over Bluetooth or wifi when the app opens | Yes, phone can be anywhere | Plug into the piano's USB to Host port and a USB charger, join wifi from the app | about $15 parts | L: firmware in C++ (open-source ESP32_Host_MIDI, MIT, already does USB host + BLE + wifi MIDI) |
| C. Pi Zero 2 W running today's code | Yes | Same as the Pi today, smaller | about $15 + SD card + power | S: works now |
| D. Keep the Pi 4 as the hub, app syncs from it | Yes | as now | owned | M: sync API |

Recommendation: design the app so capture can come from A, B or D and the engine is
the same. Start with **A for the owner's own use** (FP-30X has Bluetooth MIDI), keep
the Pi (D) as the always-on fallback, and only build **B** if the 10-minute check
(Now #2) shows the phone can't capture reliably, or when the app goes to other
people. B is the "simpler than a Pi" box: one stick, no SD card, no Linux.

### Protecting the idea (owner question 2026-10-22)

Not legal advice; a patent attorney should confirm before money is spent.
- **Patent: probably not worth it.** The code and the method have been public on
  GitHub under MIT since 2026-10-20. Turkey and Europe need absolute novelty, so that
  publication already blocks a patent there. The US allows a 1-year grace period
  for the inventor's own disclosure (until 2026-10-20 next year), but automatic
  MIDI practice timers are prior art (above), and melody fingerprinting by interval
  n-grams is well known in music search, so only a narrow claim would be left.
  A US filing with an attorney costs roughly $10–20k over its life.
- **Copyright: automatic.** The code is already protected by copyright, but the MIT
  licence lets anyone reuse what is published. Releases stay MIT forever; future
  work (the iOS app, the box firmware) can be kept private or licensed differently.
- **Trademark: worth doing before launch.** A distinctive name plus logo, filed in
  Turkey (TÜRKPATENT) or the EU (EUIPO, about €850 for one class) and the US (USPTO,
  about $350 per class), protects the brand that users and app stores see.
- **Real protection is the head start:** the pieces matcher tuned on real beginner
  playing, the engine test vectors, and the owner's own months of data and feedback.

### Path from today's Pi + web dashboard (each step ships on its own)

2026-10-30: iOS work started (owner go 2026-10-29). Private repo `kiracih/pianotrack-ios`:
Swift package `PianoEngine`, `Vectors/` copied from this repo with `Vectors/SOURCE` and
`tools/sync-vectors.sh`. Swift builds run on the owner's Mac (Xcode 26.5); iPhone paired for
wireless installs.
- 2026-10-30: capture test app on the owner's iPhone (free Personal Team): Bluetooth MIDI from
  the FP-30X works, including with the screen locked (silent-audio keep-awake). Owner: the Pi
  stays supported, it is their reliable everyday recorder.
- 2026-10-31: engine step 2, session and daily metrics, match every vector exactly (Python's
  rounding reproduced). iOS step 3 begun: Today (invite line, ring, streak, week days,
  consistency), the week as an octave, session pages (tempo, steadiness, timeline, dynamics,
  key map, pedals), settings.
- 2026-10-31 (later): engine step 3, pieces in Swift, match every vector exactly (the most
  played phrase follows CPython's set order on ties, reproduced in Swift). The app gains
  Pieces (names saved with the music's n-grams) and session replay (the same Salamander
  samples, sustain, soft pedal, speed, skip pauses). Plan steps 1, 2 and 5 done, 3 mostly;
  next: Pi sync (step 4, needs per-device tokens on the Pi first, owner's go).

1. **Phone-quality web app (now).** The current dashboard as an installable home
   screen app: phone-first layout (shipped 2026-10-22), design direction for web and
   app in docs/DESIGN.md (step 1 shipped 2026-10-24; its tokens map to SwiftUI), reminders. Proves which
   screens matter before they are rebuilt natively.
2. **Portable engine.** Golden test vectors from the Python engine (shipped 2026-10-22), then
   a Swift port of recorder, metrics and pieces that passes them.
3. **Browser mode (Web MIDI), optional.** The same page captures from Chrome/Edge/Android
   Chrome and stores in IndexedDB; export/import in the Pi's database format.
   First thing others can try with no hardware; measures demand.
4. **Native iOS app.** SwiftUI app with Core MIDI capture (Bluetooth and USB),
   the Swift engine, Today, Pieces, replay and local notifications. Capture option
   A first (see table), syncing from the Pi (D) for always-on. Android later.
5. **Capture stick (option B), if needed.** ESP32-S3 firmware that records while
   the phone is away and syncs when the app opens.
6. **Pi as hub + sync.** The app pulls sessions from a Pi on the home network or
   through the tunnel, so always-on capture and the phone app combine.
7. **Sharing and Pro.** Teacher share links, subscription (about $39/yr), then
   decide on a plug-in box only after preorders.

Owner decisions 2026-10-22: **native app, iOS first.** Consequences: the engine is
ported to Swift (checked against the test vectors), capture uses Core MIDI (Bluetooth
MIDI pairing through Apple's CABTMIDICentralViewController, USB through the Camera
Adapter), and charts are rebuilt in SwiftUI. Browser mode (step 3) becomes optional,
since Safari has no Web MIDI and it would not reach the owner's own phone.

**Research for 2026-10-23 (owner question):** can the phone itself replace the Pi as
the collector, or is there something simpler than a Pi (a USB stick-sized box)?
Points to settle: whether iOS keeps receiving Bluetooth/USB MIDI with the screen off
or the app in the background, what "leave the phone on the stand" costs in practice,
and cheap always-on options (ESP32-S3 USB-host/BLE dongle, Pi Zero 2 W, a piano's own
Bluetooth to the phone).

**Research for 2026-10-23 (owner question):** is exactly this product, or something
close, already on the market? If not, can the idea be protected, and is it worth it?
Points to settle: a fresh competitor scan beyond the 2026-10-20 market scan (apps,
piano makers, hardware dongles, patents); what can be protected (patent on the
automatic piece grouping or capture box, trademark on the name, design, trade
secrets) and roughly what each costs; and the catch that the code is public on
GitHub under MIT since 2026-10-20, which counts as prior disclosure for a patent.

## Decided and rejected

- 2026-11-09, owner: no "clean plays" in the product for now (pianotrack-ios #63 closed). The term is poor and the classification may be wrong.
- 2026-10-29: **Owner answers on the roadmap doc:** the review builds the plan's bigger
  items without asking; pieces drift fix approved (before/after on a copy of the Pi's
  data first); merge and split pieces approved (new corrections table); streak reminder
  waits for the iOS app's own notifications (no ntfy); keep the Pi 4 (no hardware
  change); product name still open. The iOS app lives in a new **private** repo
  `pianotrack-ios` (owner creates it), with tests/vectors copied in from this repo.

- 2026-10-27: **Approved and built: fair steadiness (past sessions recomputed once,
  copy kept), session uid and device for syncing, Pieces segments kept in the
  database so a restart never makes the page wait** (owner: "make all those 3").
- 2026-10-25: **Approved and built: tempo per piece, the octave week, a weekly days
  target** beside the streak (owner: "make all three"). The streak stays.
- 2026-10-22: **Rejected: "today's pieces" on the Today card** (owner didn't like it).
  Don't re-propose a per-piece summary on the Today card.
- 2026-10-22: **App: native, iOS first** rather than wrapping the web app.
- 2026-10-23: **Daily review redesigned** (owner): one agent per section plus a design
  lead, PM builds small increments itself and reports daily with tomorrow's focus.
- 2026-10-23: **Recommended against a patent** (code public since 2026-10-20, prior
  art exists); trademark on a new name instead. Owner to confirm.
- 2026-10-21: **Days follow your clock: no action.** Day boundaries use the Pi's
  time zone while times show in the browser's; the owner always plays in one zone
  (UTC+3), so this is parked. Checked 2026-10-21: the Pi is set to Europe/Istanbul
  and NTP-synced, so days already split at the owner's midnight. Revisit
  if the owner travels or ships to others.

- 2026-10-21: **Keep the random trycloudflare link** rather than buy a domain for a
  named tunnel (owner's choice). Revisit only if the owner asks.
- 2026-10-21: **Own password login instead of Cloudflare's email gate**, because
  Cloudflare's gate signs you out after about 10 s (cloudflared#1752). Switch back
  if Cloudflare fixes it.
- Rejected: **manual practice logging** of any kind (timers, forms). The product's
  point is that nothing has to be logged. Naming a piece once (Pieces) is the only
  optional input.
- Rejected for now: **sending practice data to a cloud service.** Data stays on the
  Pi unless the owner opts in.

## Done

- 2026-11-12. Plink 0.5.0: falling notes in Replay (pianotrack-ios #76). Plink 0.6.0: crash reports kept on the phone (#49) and one Bluetooth piano per device with the "another app" hint (#62). forScore guide and a pause section on the site (#53). Loop design for Replay (#64, https://claude.ai/artifact/FYYcjnPJgmRK4RMiPUxEgE) waits for the owner.
- 2026-11-13. Plink 0.6.1 and 0.6.2: Bluetooth hint says one phone or tablet per piano; share cards Week, Streak, Year, Keys (pianotrack-ios #16, closed). Versioning: test builds raise only the last number, 1.0.0 = first App Store release. Share discoverability designed (#84, https://claude.ai/artifact/4tEnR4BfPoahdvBYbiaa46), builds as 0.6.3; iCloud reconcile #61 brief for 0.6.4. On-device AI study docs/AI.md (#29): known-piece naming next, Siri read-only intents, Foundation Models after launch, no Core ML. ASO repositioned after #25 (two time-only auto-loggers exist).
- 2026-11-14. Plink 0.6.3 to 0.6.9: share discoverability (#84), tappable card pictures, and Challenges: 24 scales, 24 arpeggios, Hanon 1-20 and 6 short pieces with tempo ladders, scores for notes, tempo, steadiness, touch and articulation, a Compare view of target against played, live keys during an attempt, and a Compare card on every result (#85; #87-#90 and #97 closed). All challenges free for now with a tier field; attempts stored. Next: #91 noticing challenges in ordinary practice. Known-piece naming designed (#98, https://claude.ai/artifact/SXU9ocxpeimN5TDa8zcBH9): bundled public-domain openings, no AI.
- 2026-11-15. Plink 0.6.10: a calmer home (#111): tabs Today / Challenges / Insights, Up next on Today, History folded into a flat Insights page (tapped-day sessions, top 3 pieces plus an All pieces page with search and sort). Piece naming #98 parked by the owner. Piece corrections planned under #99 (#50 stable keys first, #105 real-practice check, #106 hide, #107 merge, #102 new pieces, #108, #109, #14); design for the first patch: https://claude.ai/artifact/PcEaU3MBhC3kD536EXBZe1. Next on the Mac: #91, then #50.
- 2026-11-16. Plink 0.6.11: Fix a piece (#50 stable keys, #106 Not a piece, #107 Same piece as…, #102 New · heard twice); iPhone signing renewed. Research #110: a 4 Jan launch needs enrolment active by about 1 Dec. Paywall design for #9 (pricing A, locked cards show your own data blurred, Free vs Plus split for the owner): https://claude.ai/artifact/AB4PfUTDKbJWJfanfHptZg. Next on the Mac: #91.
- 2026-11-17. Plink 0.6.12: Plus paywall built and switched off until enrolment (#9; one FreePlan table, StoreKit prices). Plink 0.6.13: challenges noticed in ordinary practice (#91 closed). Store description for 1.0.0 drafted (#112, needs owner). Design for #93, challenge share card and an Insights section: https://claude.ai/artifact/S76oM4knv4GVCw1fneaeue. Next on the Mac: #93 on the owner's go, then #92.
- 2026-11-18. Owner: go on #93 (0.6.14 queued on the Mac), store description approved (docs/ASO.md), Turkish term "Meydan okuma" (strings d1ebf74), paywall stays off in testing. #92 My phrase brief written (0.6.15). Research #37: Turkish word mark PLINK in classes 9 and 41 before launch, owner's call.
- 2026-11-19. Plink 0.6.14 (#93 challenge sharing, Insights section) and 0.6.15 (#92 My phrase) on iPhone and iPad; signing renewed to 25 Nov. App Store submission pack in pianotrack-ios docs/appstore/ (f364caa, 91f3f4c); website support page. Screenshot brief on #10 (waits for owner go on App Store prep). #18 tempo fix deferred to after 1.0.
- 2026-11-20. Quiet: owner said go on 1.0 screenshots (#10), queued for the Mac, which hasn't been online since. Research #23 (Turkey market): Turkish GEO guide drafted, waits for owner's native read; academy pitch after launch.
- 2026-11-21. 1.0 store screenshots captured (#10, pianotrack-ios 5971ea4: 56 raw shots, tools/store-screenshots.sh); signing renewed to 27 Nov. Next on the Mac: #74 leftover English strings (challenge names) as 0.6.16, then a daytime screenshot re-run. Research #33: silent/hybrid pianos work as standard MIDI, guide drafted; description line deferred to 1.0.1.
- 2026-11-22. 0.6.16 on iPhone and iPad (pianotrack-ios 6b0876e: challenge names, credits and stumbles a minute in de/ja/tr, #74 open for native checks). 56 framed store screenshots with captions (d9e0fa2, tools/frame-screenshots.mjs); Settings shot 7 fixed (f766acd). Next on the Mac: daytime re-take of all shots on 0.6.16 and reframe; signing renewal before 27 Nov 00:18. Research #45 (microphone capture) closed: nothing for 1.0.
- 2026-11-23. Quiet day, no builds (owner away). Research #115 native-check plan: Mac brief on #74 for a free ja pre-check and de/ja string count, as 0.6.17 before the screenshot re-take. Paid de/ja store-pack review (~$110-150) asked of the owner.
- 2026-11-24. 0.6.17 on iPhone and iPad (pianotrack-ios d0b5503): weekly recap moved to Monday (card all Monday, notification 09:00; owner 23 Nov) and the free ja pre-check (#74; owner declined a paid review). Signing NOT renewed (Xcode 'No Accounts'); expires 27 Nov 00:18. GEO check #116: page titles say 'Plink Piano' (plink-website 13c6a21), competitor note in ASO.md (aa293e3); Search Console/Bing verification asked of owner.
- 2026-11-24 late. 0.6.18 launch intro on iPhone and iPad (pianotrack-ios 8dfa60b): ~1 s Plink pop, two key presses, lands in Today's goal card; cold launch only, tap skips, Reduce Motion fade; launch screen in page colour (owner go on canvas NvV3fstsT6Rc4vi9WwdfaG).
- 2026-11-25/26. Owner away, no work.
- 2026-11-27. Signing expired 27 Nov 00:18 (owner must press Run in Xcode). Research #117: App Launch featuring nomination text in docs/appstore/featuring-nomination.md (b9bde65), submit by 14 Dec; pre-order asked of owner.
- 2026-11-28. Release prep only: featuring nomination wording updated (#118); store-page seller and EU trader questions with the owner. Signing renewal pending.
- 2026-11-29. Research #119 (rival reviews: data loss, manual logging, price): support FAQ on history, logging and stopping Plus (plink-website 4cd1cc1); post-launch lifetime-Plus test idea in MONETIZATION.md. Signing renewal pending.
- 2026-11-30. Quiet. Research #120 In-App Events: 'New Year Scales Ladder' deferred to a February event with 1.0.1. Enrolment still pending at the 1 Dec go/no-go for a 4 Jan launch.
- 2026-12-01. Go/no-go: enrolment not active, so the 4 Jan release is off; the new target follows enrolment (about 5 weeks after it is active). Research #127 Apple Ads: keyword popularity check and a small test go on the release checklist.
- 2026-12-02. 0.6.19 on iPhone and iPad (pianotrack-ios 28ab306): bug-hunt fixes #121 privacy manifest, #123 Dynamic Type, #124 localized minutes and VoiceOver on every chart, #125 Plus card 3.1.2, #126 timer; #122 part 1 background load/save. Store screenshots retaken on 0.6.19 (ee758dc). Casio guide (plink-website d66a2ff, #128). #122 part 2 (one file per day) awaits owner go.
- 2026-12-03. 0.6.20: history stored one file per day per device plus a day summary (#122 closed; save 0.01 s instead of 1-5 s; owner's real history migrated and verified). 0.6.21: pairing screen says Bluetooth audio isn't MIDI (#129). Beginner-piano guide (plink-website f6d05aa).
- 2026-12-04. Guide "How long should an adult beginner practise piano?" (plink-website a1fa139, #130). No app build; the onboarding goal default (30 min) goes to the owner as a question.
- 2026-12-05. Enrolment active. 0.6.22: Today's connection box (#131). New IDs com.plinkpiano.app (95e3825); 0.6.23 signed by the paid team with iCloud sync, on TestFlight (fe5b0c1). App Store version 1.0 filled in (7 languages, screenshots fa1dcae), not submitted. Sync status fix #133 paused by the owner. Guide: Bluetooth MIDI won't connect (plink-website 0585689, #135); in-app link #136. Filed #132 (iOS 27 SDK by April), #134 (compress history files, needs owner).
- 2026-12-06. **Plink 1.0 submitted for App Review** (version 1.0, build 37, with Plus Yearly and Monthly; manual release). 0.6.24/0.6.25: background Bluetooth fixed, sync status and first sync fixed, Can't connect? link, Plink Plus on (#133 #136 #137 closed). Preview videos and Plus promo image (#140 #141). 1.0.0 builds 33-37: one close button on the Plus sheet, plinkpiano.com links, friendly sync errors, CloudKit Session dates, gold Plus tags with locked Plus challenges and a Free vs Plus table (design A), everything locked from launch (owner). Billing grace period 16 days; 174 countries (China out, EU after trader check).
- 2026-12-07. **Plink 1.0 approved and released** (first submission). **1.0.1 (build 39, iOS 27 SDK) submitted with the Christmas in-app event** (auto release): iCloud reconcile (#61), pedal before first note (#17), LZFSE history (#134), Cancel any time + trial reminder (#139), rating prompt (#149), six carols with Melody/Both hands, event banner and Today row (#148), smoother falling notes (120 Hz), Plink Dev app for local builds. 1.0.2 on main: challenge/phrase/reminder sync (#155), 10 Burgmüller/Czerny challenges (#86), iPhone Duo layout and screenshots (#142), challenges need a piano (#154), banner fix; es-MX/fr-CA/en-AU store metadata. Next: #27 video export design.
- 2026-12-08. **1.0.1 and the Christmas event live.** 1.0.2 drafted in App Store Connect with build 40 (not submitted): adds tempo fix (#18), promoted Plus subscriptions (#157), CloudKit schema deployed to Production. Store measurement on: rank check (tools/rank_check.py), Sales and Analytics reports, daily pull into research/store/metrics. EU stores wait on Apple's trader-status check. Owner: after 1.0.2 ships, growth-only mode (fixes and growth helpers, no new features unless asked). Next: #156 share-card safe margins design.
- 2026-12-09. Store pull runs daily (Sales, Analytics, ranks with benchmark words, top-10 competitors with media for Marketing's nightly analysis). Plink is available in US/GB/CA/AU (lookup finds it, brand search #5 US) but not yet ranked for generic English phrases (indexing). TR ranks #3 for "piyano çalışma". #156 safe-margins canvas https://claude.ai/artifact/5KRGEpdYxaoc3J77fawdmM awaits owner go.
- 2026-12-10. **1.0.2 released** (promoted Plus #157, es-MX/fr-CA listings, sync of challenges and phrases). Growth-only mode from now on: fixes and growth helpers only. Build 40 crash found (watchdog: Live Activity request in background on every Bluetooth note, also in 1.0.1) and fixed. **1.0.3 ready, not submitted**: build 43 = crash fix + Story share-card safe margins (#156), What's New, es-MX keywords, new English promo text. First Analytics: 74 impressions and 2 downloads over 7–8 Dec; TR "piyano çalışma"/"piyano takip" #1.
- 2026-12-11. Quiet growth day. First US rank: "piano practice tracker" #48 (US indexing is partial: only one of three brand probes ranks). Store pull split by the owner: App Store numbers and website stats at 08:47, ranks and competitors at 19:17 before the nightly research. Website stats live (47/23/23/7 visits for 7–10 Dec). Marketing's Spanish terms added to the popularity read (#160). 1.0.3 still waits for the owner's submit.
- 2026-12-12. 1.0.3 submitted (owner, 11 Dec; crash fix, Story safe margins #156, promo text in 9 languages). Owner ideas checked with Marketing: in-app virtual piano (#173) not now (no velocity, small range, blurs "really play", saturated market; revisit at ~50 web-piano plays/day); no-piano practice like ear training and quizzes (#175) as content first, in-app ear quiz on the Challenges engine later if it gets traction. EU still trader status not provided.
- 2026-12-13. 1.0.3 live (12 Dec); growth experiment running (promo text in 9 languages, es-MX keywords; judged on US impressions). #173 virtual piano parked by the owner; #175 no-piano practice stays research only (Marketing leans to knowledge challenges played on the real piano). 3 downloads in total.
- 2026-12-14. Owner bug #176 fixed (week share screen closed mid-share; the card now waits for a finished share). Design for share cards of past weeks (#177, https://claude.ai/artifact/2sUB6hyVA9junrCuXsLiu9) and a "Rate Plink" link in About (#179, from Marketing's ratings research #178) wait for the owner; planned with the fix as 1.0.4. Ratings count per store added to the morning pull.
- 2026-12-15. Quiet day: 6 downloads in total, 0 ratings; TR "piyano pratik" up to #8. 1.0.4 scope (#176 fix, #177, #179) waits for the owner.
- 2026-12-16. Owner: the quiz feature ships as 1.1.0. Joint plan https://claude.ai/artifact/56NK6L1jt65H5Se7kUqGzX: 1.0.4 = #176 fix + #177 + #179 + sync safety; 1.1.0 = Knowledge challenges (note reading, interval ear training, Name that tune; ~8 Mac days, #175). Christmas first-week guide live on plinkpiano.com (plink-website 69d4689). Ranks flat (US 55).
- 2026-12-17. EU storefronts live (DSA approved; DE first ranks "übetagebuch" #3, "übezeit" #10). Owner: skip 1.0.4; 1.1.0 goes live Sun 20 Dec with Learn as a 4th tab (teal), level path, 85 levels in 17 units incl. new Ornaments category (#184, build 45), quiz bugs #183 fixed; build 44 had the first Knowledge version (#182) plus #176 #177 #179. Owner OK on the 1.1.0 store plan (keywords, keyword subscription names, A/B test 1).
- 2026-12-18. 1.1.0 (build 47, Learn free/Plus marks) submitted by the owner 17 Dec, waiting for review; A/B test 1 "Learn first" (different first 3 shots, header and search art) starts after release. Owner chose the ASO calendar: keyword/subtitle per locale at most every 4 weeks; 1.1.1 (27 Dec) = German description line (subscription names went into review with 1.1.0), then Learn in-app event, theory custom product page, EN/TR/JA subtitles (17/24/31 Jan).
- 2026-12-19. 1.1.1 brief #185: plink://learn deep link for the Learn in-app event (3 Jan), German description line, quiz fixes. Mac offline (Claude sign-in), pulls pending.
- 2026-12-20. 1.1.0 still in review (holiday queue). Learn in-app event moved to 11 Jan - 10 Feb (owner), submitted with 1.1.1; featuring nomination 11 Jan sent once 1.1.0 is live. #185 code done (783d5bc). Rank tool forces fresh search results (Apple caches up to 24 h).
- 2026-12-21. 1.1.0 LIVE (Learn tab). A/B test 1 "Learn first" running; featuring nomination submitted (11 Jan). 1.1.1 build 48 on TestFlight (#185), waits for the owner with the Learn event.
- 2026-12-22. 1.1.1 + Learn event submitted together (auto release). DE "übetagebuch" #1. #188: rating prompt after a good Learn round (Learn-only users can qualify), next build.
- 2026-12-23. 1.1.1 rejected: 2.3.4 previews read as device frames (now full screen, fd89be3) and 2.1 new hardware pairing video of the current version (owner filming). A/B test 1 stopped after 2 days, recreated as test 1b with the new previews (draft). Learn event not rejected. First EU download (DE, 21 Dec).
- 2026-12-24. 1.1.1 (49, Learn-key fix #190) resubmitted 23 Dec, rejected again under 2.3.4 only (caption band = framing, slogans = ad); owner replied asking bug-fix approval, previews fixed in 1.1.2 (no-text, 28663d3). Store media check added to RELEASING.md. First Plus trial (DE). JP ranks back; GB "piano practice tracker" #12. #191 version 2 personal plan (backlog).
- 2026-12-25. Overnight bug pass: #193-#199 fixed (worst #198: a piano key closed any open sheet for Now Playing), 1.1.2 (50) prepared on main, not uploaded. Theory custom product page shots framed (a30088d). JP rank probes 読譜/音程/相対音感 (ddeedba). 1.1.1 still awaiting Apple's answer to the bug-fix reply. US "piano practice tracker" #19, GB #15.
- 2026-12-26. Onboarding A built (Learn as a main part, swipeable steps with dots, everyone lands on Today) plus a one-screen Plink Plus paywall used everywhere (#202 #203). 1.1.2 (50) on TestFlight, not submitted. 24 Dec best day: 7 downloads, 85 impressions. JP ranks up broadly; GB "piano practice tracker" #11. 1.1.1 still awaiting Apple.
- 2026-12-27. 1.1.1 approved and released. 1.1.2 gains recording fixes (#205: one note per key across USB+Bluetooth, no piled late batches, read-time repair of old broken sessions, backups with odd sessions restore again), smooth falling notes (#204) and backward-compatibility tests from every released version (#206). Build 52 in Plink Dev, not on TestFlight. JP sublines for store shots 1-3 rendered (#207), not uploaded. 25 Dec record 145 impressions; US tracker #13, GB tracker fell to #77.
- 2026-12-28. 1.1.2 ready in App Store Connect with build 54, not submitted. Clean previews and 96 retaken screenshots pass the media check, and the new age-rating answers are in. Build 53 added a one-time age-range check where Apple says the law requires it (#208). Build 54 fixed the remaining cable+Bluetooth doubled notes (about 4% to 0) and held notes when the cable recording stops in the background. Teal Learn-first test set is ready for review. US "piano practice tracker" #8, our first top 10; GB still down after the release dip (#209).
- 2026-12-29. 1.1.2 (build 54) waiting for App Review since 28 Dec 20:54 UTC, set to release automatically. The teal Learn-first test is a draft in App Store Connect. The rare doubled-note case with cable and Bluetooth both on is parked (#210, owner). The EN, TR and JA subtitles move to one 18 Jan release (#209). A second trial started (US). Search conversion is about 1.1% (#211).
- 2026-12-30. 1.1.2 still in App Review. Test 1b is teal only (owner). A "who it's for" shot 1 is rendered for a later test, and bolder search-result art is noted for the test after teal (#213). rank_check now covers Mexico. The 18 Jan subtitle words are proposed and await the owner (#212). "piano practice tracker" is up in all four English stores (US #12).
- 2026-12-31. Quiet day, holding binaries. 1.1.2 (b54) still in App Review. First paid yearly (DE) was refunded on 30 Dec. Mexico probes added to the rank check (#1 to #3 for "diario" phrases). US "piano practice tracker" #8.
- 2027-01-01. 1.1.2 (b54) LIVE 00:56 UTC. Teal PPO test 1b submitted to Apple alone (owner starts it on approval; 14-day look before 18 Jan). DE refund confirmed in sales (net 0). First App Sessions data (30 Dec). Release-day rank dip in JP/TR (re-index).
- 2026-11-11. Plink 0.3.1 ("steady" replaces "clean", owner 10 Nov) and 0.4.0: leave out and timed pause, plus the Bluetooth pairing note (pianotrack-ios #65, closed). Guides for Yamaha Smart Pianist and Kawai PianoRemote on the site (#82, plink-website 0a00882). Design canvas for falling notes in Replay (#76, https://claude.ai/artifact/LjB2TDTqy3Hb2mz3YiuA9z) waits for the owner. The iPhone build's free signing lapsed and was renewed; it runs to 18 Nov.
- 2026-11-10 review. Design canvas for leave out and pause (pianotrack-ios #65, https://claude.ai/artifact/9BeACvavfz4kexDsEkSkDo) waits for the owner. #13 and #80 closed. Guides and ASO keywords updated for manual practice (plink-website 200cdb3, pianotrack-ios 34f0309).
- 2026-11-09 and 10. Plink 0.2.0: export and import (#13), German, Japanese and Turkish in the app (#74 step 1), versioning starts (0.x.x in test, CHANGELOG and tag per build). Plink 0.3.0: manual practice (#80), with a timer, add past practice up to 7 days, Control Center and Siri. Both installed on the iPhone and iPad.
- 2026-11-08 review. Export and import design canvas (pianotrack-ios #13, https://claude.ai/artifact/GFT85YEU9RsCDDNQgTnxMp) waits for the owner. Mac build briefs on #13, #49 crash inbox and #62 one piano between two devices. ASO metadata for de, ja and en-GB (#75).
- 2026-11-07 review. First-run fixes (#68) merged and installed on the iPhone and iPad. Store metadata, launch markets and the brand-name rule are in pianotrack-ios docs/ASO.md. Website guides for search and AI assistants are on plink-website. Filed #76 falling notes, #80 manual practice; #13 is now owner-asked export and import. Pi leftovers #7 and #21 closed. Owner rules: code is built on the Mac; every thread picks from Backlog.
- 2026-11-06 review.
  - The Pi is discontinued (owner, 5 Nov). This repo's engine is frozen, and engine work lands in Swift in pianotrack-ios.
  - Shipped and installed:
    - reminders (#3, closed): daily, streak saver, come-back nudges, weekly recap, sound choice, quiet while open;
    - device timestamps for every note, which fixed overlapping keys in replay (#72, closed, 1e87a56).
  - The website is live at kiracih.github.io/plink-website: home, privacy and terms.
  - On branch review/2026-11-06, waiting for the Mac:
    - the streak chip no longer clips (#70);
    - privacy and terms links in Settings (#69);
    - 14 daily reminder lines.
  - Clean plays (#63) is still on review/2026-11-05-cleanplays.
- 2026-11-05 review.
  - Built: the practice reminder rule in Python: `usual_start` and `nudge`, the nudge.json vector, and whole `plays` per piece (5291cf6).
  - On branch review/2026-11-05 (e82fdc3, waiting for `swift test` on the Mac):
    - the Swift `Reminders` engine (#3);
    - clean plays in Swift (#63);
    - the privacy copy now says "your devices and your own iCloud only if sync is on";
    - the iPad first run drops the Lock Screen line.
  - Filed #68 (first-run bugs, sample reachable after "connect later") and #69 (privacy policy page, needs the owner's Pages click).
- 2026-11-04 evening review. Owner items:
  - iPad support installed (#41);
  - the Plink icon picked and installed (#5, 6c5165c);
  - the name "Plink Piano: Practice Tracker" approved (#11). The in-app text rename is on branch review/2026-11-04-plink and waits for the Mac and "install".
  - iCloud sync built behind a switch until enrolment (9809207, docs/SYNC.md in pianotrack-ios). The owner is enrolling in the developer program; the ID check was rejected and is with Apple support.
  - Closed #2, #46, #47 and #48, which are installed. #34 robin not planned.
  Built: clean plays per piece in the engine (b93b19f). Designed: the first-run canvas (#4).
  Filed: #61 to #65. The repo-split questions are dropped until the owner raises them.
- 2026-11-04 review (for 3 Nov): owner items done and closed: screen-locked Bluetooth
  recording (#43), most used keys in 3D (#42), Now Playing (#36), replay pedal crash (#44),
  navigation A with Today / History / Insights and a Settings sheet (3264924). Pieces drift
  fix in the engine (0b1d988). On branch review/2026-11-04 for the Mac: history safety
  (#46), replay crash paths (#47), Bluetooth rejoin after relaunch (#48), drift fix port.

- 2026-10-30 review: the seek bar zooms to the loop while looping (an 8 s loop went from
  under 2 px to about 80 px on a phone); small trend values keep one decimal ("Now 3.3",
  matching the piece's line). iOS: private repo `pianotrack-ios` with the Swift engine
  package, recorder ported and tested against all four vector files (build on the Mac
  pending).

- 2026-10-29 review: Loop this spot in the replay (Loop ±4 s around a ▶ jump, −5 s / +5 s,
  Space plays, no double start while the piano loads); the public demo only replaces a
  database it built itself. Owner ask: This week days at 1.5× the goal or more turn deep
  brass with the multiple engraved (1.5×, 2×, 3×), on the dashboard and the week card.
- 2026-10-28 review: opening a session never runs a Pieces pass (it answers pending and
  finds them in the background); ▶ on a trouble spot, a recording or Listen starts
  playing; backups and the dashboard download leave out the remote login's cookie key.
- 2026-10-28 (owner: "do all those 3 new metrics"): stumbles per piece (pauses far longer
  than the piece has at that spot), longest clean run with your best, trouble spots with
  ▶; the session page leads with stumbles and clean run, steadiness and the rest under
  Details. Not yet: restarts without a pause, and the Trends card still shows steadiness.
- 2026-10-27 evening (owner go): steadiness as a share of the beat (a 3.5% wobble
  scores about 75 at any tempo; stored sessions recomputed in the background after
  start, copy kept as `<db>.pre-metrics-v2.db`); every session has a `uid` and
  `device`; Pieces keep each session's segments (migration 3), `/api/pieces` answers
  503 "warming" instead of making you wait.
- 2026-10-27: Today: on Mondays, how last week went ("Last week: 6 of 5 days, 3h 10m.
  Target met."), `last_week` in `/api/summary`. Falling notes easier to read: pressed
  keys in felt shades, a brass landing line, 230 px on phones, nothing drawn off screen.
- 2026-10-26 evening (owner request): 3D key map and falling notes in the replay
  (three.js 0.180.0 bundled, served from the Pi); deployed to the Pi.

- 2026-10-26: Pieces: every recording of a piece, newest first, each with ▶ from where the
  piece starts (owner idea); `history[].offset` in `/api/pieces`. Today: "One day off
  doesn't undo a habit" after one missed day, "Welcome back" after a longer break.

- 2026-10-25 (owner go): Pieces tempo timed by phrase per piece (correlation with the real
  tempo 0.91–0.99, was 0.07–0.30); the week as an octave; weekly days target (default 5);
  tips close when you tap elsewhere or scroll.
- 2026-10-25: Pieces: a new session is added to the kept matcher (under 1 s instead of
  about 17 s after practice with 400 days of data; same pieces as a full regroup).
- 2026-10-25: Today: an invite line above the ring ("5 min keeps your 8-day run going");
  the week chart's goal label is no longer hidden by bars.
- 2026-10-24: Piano-room look, step 1 (docs/DESIGN.md): felt and brass palette in both
  themes, serif headings and figures, Today without a card, focus ring, theme colour
  follows the toggle.
- 2026-10-24: Pieces: "then → now" line per piece (first 5 vs last 5 sessions, medians).
- 2026-10-20: MIDI collector, sessions, metrics, dashboard, simulator.
- 2026-10-20: Key heatmap over 7/30/90 days, soft pedal stats, home screen icon.
- 2026-10-20: Session replay with grand piano sound and live keyboard.
- 2026-10-20: README screenshots generated by script; docs checks in tests.
- 2026-10-21: Boot waits for network time (no RTC on the Pi).
- 2026-10-21: Remote access through a Cloudflare Quick Tunnel.
- 2026-10-21: Password login for tunnel visitors; replay fixed behind Cloudflare.
- 2026-10-23: Key map: usage bands on white and black keys, Top black keys row.
- 2026-10-22: Engine test vectors (Now #2 of 2026-10-22): `python3 -m pianotrack vectors`, four cases in
  `tests/vectors/`, format in docs/engine-vectors.md, checked by tests/test_vectors.py.
- 2026-10-22: Phone-first page order: Today, week, Pieces, sessions first on a phone;
  one Trends card (tabs on a phone); Pieces table fits the phone width; trend notes
  say "no change" instead of "up 0".
- 2026-10-21: Pieces trial steps 1 and 2: matcher, `pieces` report, dashboard Pieces
  card with naming and Listen. Live on the Pi.
- 2026-10-21: Nightly backups with Mac copy (launchd agent pulls on login, wake and
  hourly), Download backup, Back up now, restore. Live on the Pi; first Mac pull verified.
