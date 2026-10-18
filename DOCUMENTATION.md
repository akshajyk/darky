# darky — Project Documentation

> Complete 5-page engineering documentation. Part of the Alivelyyy coding-history dossier (generated 2026-10-18).

## darky

> *darky is the personal "flex card" one-pager for the online persona **Darkyyy** (darkyy.xyz): a 25-file, zero-framework HTML/CSS/JS experience with a looping mp4 backdrop, a custom image ghost-cursor, a GSAP 3.12.2-driven card entrance with 3D tilt, five selectable ambience themes, nine collectible-style role badges, a triple typewriter (tab title, name, bio carousel), a browser-gated click-to-enter screen with background music, and live Discord presence streamed from the Lanyard REST API. It is the dossier's purest "designer artifact" — vanity, aesthetic and atmosphere over database or logic — and it shipped to a live custom domain in just two commits.*

| Fact | Value |
|---|---|
| GitHub URL | https://github.com/Alivelyyy/darky |
| Visibility | Private |
| Created | 2026-03-08 |
| Last pushed | 2026-03-08 |
| Primary language | HTML |
| All languages | HTML (1,120-line single page), CSS (inline `<style>` engine + a 775-line unlinked `style.css`), JavaScript (812-line `script.js`), plus media assets (8 GIF, 6 PNG, 4 ICO, 2 TTF, 1 MP3, 1 MP4) |
| Total files | 25 |
| Total commits | 2 — `9ee039f` "Add files via upload" (2026-03-08), `686653d` "Font" (2026-03-08), both by A L I V E |
| Live site | https://darkyy.xyz (GitHub homepage field: https://darky-alpha.vercel.app) |
| Category | Personal bio/presence card site (vanity profile page, media-heavy) |

### 📄 Page 1 — Overview & Purpose

#### What it is
`index.html` (1,120 lines) opens with `<title>Darkyyy</title>` on a black stage: a muted looping `assets/background.mp4` at full-viewport `object-fit: cover`, a `.custom-cursor` 40px PNG that replaces the native cursor (`* { cursor: none !important; }`), and a z-30 start screen that types *"Click to enter..."* with a blinking caret. Behind the gate sits a 820px × 332px frosted-glass profile card — `rgba(0,0,0,0.7)`, `backdrop-filter: blur(10px)`, 15px radius — presenting **Darkyyy**: 150px circular avatar wrapped in an animated radial-gradient **orbit ring**, a 32px display name set in the custom `Ritual of the Witch` typeface, nine hover-tooltipped badges, a live Discord status line (`#discord-activity` defaults to *"Loading Discord activity..."*), a rotating typewriter bio, two-bold Unicode bio lines, three social links, and a *"Profile Views"* visitor pill.

#### The persona-card culture it serves
The badge box (`.badge-box` / `.badge-box-inner`) recreates the Discord "profile awards" economy: `.gif` tokens for **Staff Member, Owner, Partner, Developer, Bug Bounty, Owner Of /idk, Owner Of idk, Verified, Rule Maker** — including two deliberately ironic *"Hated by many/skidders"* awards shipped as separate GIF assets. Below the card, **Programming Skills** slide in as a swap view: Python 99% (red-orange gradient), html/css 95% (blue gradient), Js 70% (green gradient, helpfully attached to a `#golang-bar` element id — a leftover from an earlier Go-coded iteration). The bio carousel types two lines in mathematical-bold Unicode: *"𝗣𝗲𝘁 𝗸𝗶𝘁𝘁𝗶𝗲𝘀 𝘀𝘂𝗰𝗸 𝘁𝗶𝘁𝘁𝗶𝗲𝘀"* and *"𝗙𝗼𝗼𝘁𝗯𝗮𝗹𝗹 𝗽𝗮𝘀𝘀𝗶𝗼𝗻, 𝗺𝘂𝘀𝗶𝗰 𝗼𝗯𝘀𝗲𝘀𝘀𝗶𝗼𝗻"*, and the page carries gold **football-themed accents** (`#FFD700` avatar border + `border-left` on the bio).

#### The live Discord layer
The one piece of *real* data: `#discord-activity` is filled every 15 seconds from `https://api.lanyard.rest/v1/users/1105543518908338319` — Lanyard's public Discord presence gateway. The renderer prioritizes richest-status-first: a type-0 activity becomes `Playing <name> (<detail>)`, a type-4 custom status is quoted verbatim, offline renders `"Offline"`, and anything else renders `"Online (Dnd/Idle/Online)"`. Failure is user-friendly: the `user_not_monitored` error code swaps in the message *"Join Lanyard server to show status"* acting as a live CTA link opening `https://discord.gg/lanyard`.

#### The vanity statistics gag
`index.html` ships a static `<span id="visitor-count">1.3k</span>`, but `script.js` `initializeVisitorCounter()` immediately rewrites it from `localStorage`: a counter seeded at **182,309** ("totalVisitors = 182309" on first visit), incremented exactly once per browser (`hasVisited` guard), then rendered with `toLocaleString()`. It is a mock leaderboard of one — an authored flex rather than a metric.

#### Positioning & users
This is a e-persona hub for Darkyyy's Discord/Roblox/Spotify presence: the social row deep-links `open.spotify.com/user/31b4mxkpi44labip5ate4bwbpwcy`, `discord.com/users/1105543518908338319`, and a Roblox profile-share URL. Think carrd/bio-link site, but self-coded — built to flex coding skill ("Bug Bounty", "Developer") as much as taste. In the portfolio story, it is the dossier's first HTML-primary project and the earliest fully designed artifact of the 2026-03 cluster.

#### Evolution evidence from git history
Two commits, one day apart-in-minutes: `9ee039f` "Add files via upload" and `686653d` "Font" — the second commit exists purely to add `assets/Ritual of the Witch.ttf` for the display name font. The metadata trail (`darkyy.xyz` as repo description, `darky-alpha.vercel.app` as homepage) shows an alpha Vercel slot graduating to a paid-looking custom domain — the developer bought and wired his own domain for a persona page before most bigger projects had one.

### 📄 Page 2 — Technology Stack & Architecture

#### Framework inventory: none
There is no `package.json`, no bundler, no framework, no router, no CSS preprocessor and no CI. The stack is exactly three files plus one CDN script:

- **HTML**: one `index.html` — 1,120 lines, of which ~905 are an inline `<style>` block (the entire design system) followed by the DOM skeleton (start screen, video, glitch/hacker/snow overlays, profile block, skills block, results button, controls, five `<audio>` players) and the load order: `gsap.min.js` v3.12.2 from `cdnjs.cloudflare.com` → local `script.js`.
- **JS**: `script.js` — 812 lines of vanilla ES6 attached to DOMContentLoaded: element-by-id wiring of ~40 nodes, GSAP calls, two typewriter engines, the Lanyard fetcher, theme/sound/tilt handlers.
- **CSS**: the live engine is inline; bare `.style.css` (775 lines) is a leftover — a grep for `style.css` and `stylesheet` in `index.html` finds **only** the Google Fonts `<link>`, so `style.css` is never fetched by the browser. Its richer experiments (per-theme cursor `hue-rotate`, conic-gradient `.animated-border`, `.led-border` sweep, social-icon `.shine` overlay, a German comment *"Flüssigere Transition"*) document ideas whose best pieces were merged into the inline sheet.
- **Fonts**: `@font-face` loads `assets/Ritual of the Witch.ttf` (used by `#profile-name`); everything else is `Courier New, monospace`. A Google Fonts link loads `Retro Gaming` — never referenced by any `font-family`, another shipped-but-unused asset alongside `LAZZER.ttf` and the GitHub icon (grep across `index.html`/`script.js` shows zero references).

#### Asset layer (19 of 25 files)
`assets/` is the content: `background.mp4` (single shared video for all themes), `music.mp3` (single shared track — five `<audio>` elements each point at it, one per theme slot; only the home player starts unmuted at volume 0.3), `profile.png` avatar, `custom_cursor.png`, social icons (Spotify/Discord/Roblox PNGs), the developer.png badge, 8 GIF badges (staff/owner/partner/verified/rule_maker/bug_bounty/hated_guns/hated_fakecrime), and 4 skill icons (`python.ico`, `html.ico`, `js.ico`, plus an unreferenced `github.ico`), 2 fonts.

#### Theme architecture
Five themes are selected by bottom-center circle buttons labeled `1`–`5` (`home/hacker/rain/anime/car`), flipping a single body class that cascades through the design: per-theme `--primary-color` (`#00CED1` cyan, `#22C55E` green, `#1E3A8A` navy, `#DC2626` red, `#EAB308` gold) recolors the avatar orbit ring via CSS variable; per-theme card border colors (`.rain-theme #profile-block` etc.); overlay layers (`#hacker-overlay` mix-blend screen, `#snow-overlay` z-15) and z-index shuffling for which sheet draws above the card. The video is *not* swapped — `switchTheme()` fades opacity to 0, retargets the identical `background.mp4`, and fades back: the theming is atmosphere-carried by music, overlays and accent colors, not by footage.

#### Responsive & input strategy
A single dense `@media (max-width: 430px)` block rebuilds the mobile layout — 90vw/350px cards, 120px avatar, stacked profile header, centered badge group, smaller controls — and every JS handler is written twice (`click` + `touchstart` with `preventDefault()`). Touch input is detected with `window.matchMedia("(pointer: coarse)")` into a `body.touch-device` class, the cursor div follows `touches[0]` and hides on touchend. The video opts into iOS with `playsinline webkit-playsinline`.

#### Deployment
No build step: the repo root *is* the site, so deployment is static-host trivial — evidenced by the `darky-alpha.vercel.app` deployment plus the custom domain `darkyy.xyz`. Media-first loading (8 GIFs + mp4 + mp3 all eager) is the only "performance" consideration; there is no lazy-loading, meta description, OG tags, favicon link, or sitemap — the page is purely experiential.

#### How to run
Clone → open `index.html` (or serve statically). All that is needed is a browser; nothing compiles, and all third-party runtime deps (GSAP 3.12.2 CDN, Google Fonts) are live links, so an offline mirror needs vendoring GSAP.

### 📄 Page 3 — Features & Functionality (Feature-by-Feature)

#### Click-to-enter gate (`#start-screen`)
A full-screen `rgba(0,0,0,0.9)` blur overlay types `"Click to enter..."` at 100ms/caret-blinking; clicking (or tapping) it hides the gate, unmutes and waits for `backgroundMusic.play()`, then triggers the entrance sequence — GSAP `fromTo(profileBlock, {opacity: 0, y: -50}, {opacity: 1, y: 0, duration: 1, ease: 'power2.out'})`, adds `.profile-appear` and turns on the avatar orbit. This doubles as an autoplay-policy workaround: sound only starts after a verified user gesture.

#### Profile card
- **Avatar system**: mouse-enter flashes a full-screen `.glitch-overlay` for 500ms; click/tap triggers a one-shot `fast-orbit` (0.5s) of the gradient ring before reverting to the standard 3s orbit — implemented by removing/re-adding classes and forcing reflow (`void profileContainer.offsetWidth`).
- **Name typewriter**: types "Darkyyy" at 300ms/character, full-write then a **10-second hold** before deleting back, with a 10% random `.glitch` class flicker every tick and a live blinking caret.
- **Bio carousel**: cycles the two bold Unicode taglines (150ms type / 75ms delete / 2s hold), carving through the string slice-by-slice like the name engine.
- **Badge shelf**: nine 22px pictograms in a pill inset with `box-shadow: inset 0 0 10px` glass, each revealing a 120px tooltip on hover (*Staff Member*, *Owner*, *Partner*, *Developer*, *Bug Bounty*, *Owner Of /idk*, *Owner Of idk*, *Verified*, *Rule Maker*) with a 1.2× hover scale.
- **Live Discord status**: the Lanyard-driven line — first-class dynamic content for a static site.
- **Social dock**: three icon links with `scale(1.4) rotateY(15deg)` hover and a page-wide `soft-glow` breathing filter animation; Spotify and Discord profiles are hard-linked while Roblox uses a share-code URL.
- **Visitor pill**: eye-icon chip with tooltip "Profile Views" and the localStorage-until-next-century count.

#### Programming Skills swap view
Visible only in the hacker theme via a top-center **"View Results"** pill (plus a *"Click again to return to profile"* hint bubble). Pressing it slides the profile card out (`x: -100`) while the skills card enters from `x: +100`, then animates the three skill bars upwards over 2s (`power2.out`): the desktop click handler fills 99%/95%/70% to match the on-screen numbers, while the `touchstart` twin fills 87%/45%/30% — an actual shipped inconsistency between the two code paths (and the "Js" row still sits on a `golang-bar` id, confirming an earlier Go iteration).

#### Five-theme ambience engine
The bottom control bar buttons 1–5 re-theme the whole stage through `switchTheme()`: crossfade video, pause the previous `<audio>` and start the theme's own player (all five players load the same `assets/music.mp3`; only home is unmuted at boot), hot-swap the body theme class (retinting every border and the `--primary-color`-driven orbit glow), raise/lower the hacker and snow overlay layers, and — for rain — re-layer the overlay *above* the profile card via `overlayOverProfile` z-index manipulation. The hacker theme additionally reveals the "View Results" skills swap; every other theme hides it. Native scroll stays hidden (`body { overflow: hidden; }`) as the page is a single immersive scene.

#### Sound & glass controls (`top-controls`)
A volume slider (`min 0 max 1 step 0.01`, initial 0.3) drives `currentAudio.volume`; clicking the speaker icon toggles mute and swaps the inline SVG path for a muted glyph. A transparency slider (initial 0.7) scrubs the card's glass level — `rgba(0,0,0,{opacity})` backgrounds with `blur({10 × opacity}px)` on both profile and skills blocks, and at value 0 fully removes background, border and blur while forcing every inner element back to full opacity (a built-in "clean screenshot mode", enforced both in JS and by chains of CSS `opacity: 1 !important` rules).

#### Custom cursor & touch mode
The 40px `custom_cursor.png` tracks `mousemove` (or touchmove) with `translate(-50%, -50%)` centering; `mousedown` squeeze-scales it to 0.8 and back on mouseup. Instead of a hover cursor-detection, the site fully hides native focus outlines (`*:focus { outline: none; }`) to keep the stage cinematic.

#### Tab-title theater
`animateTitle()` drives the browser tab itself: the title becomes a typing terminal — `"(Darkyyy)"` typed at 100ms, deleted at 50ms after a 2s pause, a blinking `|` caret at 300ms, and a 10% chance each tick of injecting a random glitch character from `"!@#$%^&*()"` for 100ms — so the tab flickers like a corrupted command line.

### 📄 Page 4 — Code Internals & Systems Design

#### Boot sequence
`<body class="home-theme" onload="initMedia()">` starts media before JS even mounts: `initMedia()` sets the home audio to volume 0.3/muted, `load()`s both video and audio, starts the video muted immediately (browsers allow that), and kicks audio muted with `Promise.all(playPromises)` so both streams align. Two `DOMContentLoaded` listeners follow: one spawns `animateTitle()` (the tab title engine); the other is the 790-line core that wires the page.

#### State model
Everything is closure-scoped inside the big handler: media refs (`backgroundVideo`, five audio elements), control refs, UI refs, and nine state variables (`currentAudio`, `isMuted`, `isTouchDevice`, `isShowingSkills`, the typewriter states, the visitor count). There is no persistence beyond two `localStorage` keys (`totalVisitorCount`, `hasVisited`) — the visitor counter is effectively the app's only "database", seeded at 182,309 to bootstrap a persona scale.

#### `switchTheme()` mechanics
A single function parameterized as `switchTheme(videoSrc, audio, themeClass, overlay = null, overlayOverProfile = false)` orchestrates cross-theme change: GSAP fades the video to opacity 0 over 0.5s (`power2.in`), then in one completion callback it swaps the video source, pauses/resets `currentAudio`, promotes the incoming theme's player (restoring the last-used volume *and* mute state), swaps the body class, hides both overlays by default, shifts `profileBlock`/`skillsBlock` z-index (10 vs 20) when an overlay should draw on top, shows the named overlay, handles the hacker-only results button, fades the video back in, and finally restarts the avatar orbit (via class remove + `offsetWidth` reflow + re-add). The theme→color mapping is one switch statement writing `--primary-color` onto `document.documentElement`.

#### Lanyard status pipeline
`fetchDiscordActivity()` is defensive end-to-end: `res.ok` guard → `throw` on HTTP failure; `data.success` guard → maps `error.code === "user_not_monitored"` to the actionable *"Join Lanyard server to show status"* text with `onclick` opening `discord.gg/lanyard`, or a generic *"Status unavailable"*; then a precedence ladder over `data.data.activities` (type 4 custom status state → type 0 activity `Playing X (state)` → presence `Online (Capitalized)`) before writing `textContent` (no innerHTML anywhere). Run once at boot, then `setInterval(fetchDiscordActivity, 15000)` — no cancellation logic, so the polling is fire-and-forget.

#### Physics & motion internals
`handleTilt(e, element)` computes element-rect-centered coordinates (branching for `touchmove.touches[0]`), maps pointer distance onto ±15° of `rotationX/rotationY`, and tweens it with GSAP `transformPerspective: 1000` at 0.3s `power2.out` — with paired `mouseleave`/`touchend` tweens returning to identity. The typewriters share one pattern (index cursor over a target string, appending a variable caret, random glitch class) but are instantiated three times with different targets and cadences (name 300/150ms + 10s hold; bio 150/75ms + 2s hold + message-pointer modulo; start screen 100ms one-shot).

#### Error handling & code hygiene
Every `.play()` call is wrapped (`.catch(err => console.error(...))`), the cursor-trail attempt is try/catch'd, and the Lanyard call catches fetch errors into a *"Status error"* fallback. That hardening is honest-by-necessity: `new cursorTrailEffect({length: 10, size: 8, speed: 0.2})` is invoked twice against a class that is **never defined** in the file — it always throws, is always caught, and the console always reports *"Failed to initialize cursor trail effect"*, while the paired `.cursor-trail` / `.cursor-trail-dot` CSS stays vestigial. The very top of the file carries the author's own assessment: `// i dont know much about js but atleast i got the work done` (line 2) — next to a `let hasUserInteracted = false;` never referenced again. This is a shipped site that documents its own shortcuts — charming, and diagnostic gold.

#### What's absent (worth knowing)
No favicon/meta/OG/SEO instrumentation at all (the only `<head>` metadata is charset/viewport + the fonts link); no keyboard-only accessibility path (cursor hidden, focus outlines stripped); no cleanup for the multiple perpetual `setInterval`s; music is one shared track regardless of theme despite five players. The design intent is a cinematic scene, and the absence list is a scope decision, not an accident.

### 📄 Page 5 — Development Timeline, Skills & Resume Highlights

#### Timeline (2 commits, 2026-03-08)
| Date | Milestone | Commit |
|---|---|---|
| 2026-03-08 | Full site lands in one upload: 1,112-line HTML experience + 812-line engine + 19 media assets (background.mp4, music.mp3, 8 GIF badges, cursor, icons, one of two fonts). | `9ee039f` "Add files via upload" |
| 2026-03-08 | Second same-day push dedicated to typography: the "Font" commit (full hash `686653debc94ed7d64f6025f9e5e26a314f4a8f6`) adds the `Ritual of the Witch.ttf` display typeface — the only content-level revision he cared to version. | `686653d` "Font" |

The GitHub metadata trail (`darkyy.xyz` in the description slot; `darky-alpha.vercel.app` as homepage) shows the alpha Vercel slot graduating to a custom domain — this persona card outlived its alpha hosting.

#### Technologies practiced
Vanilla HTML/CSS/JS at scale without frameworks (1,700 hand-managed lines of markup+style+script); CSS variable-driven theming (`--primary-color` recolor chain across pseudo-elements); `backdrop-filter` glassmorphism; CSS keyframe systems (orbit/fast-orbit, glitch, titleGlitch, soft-glow); GSAP 3.12.2 (fromTo entrances, crossfades, 3D `rotationX/rotationY` tweens with `transformPerspective`, bar-fill timelines); browser autoplay policy choreography (muted preload → gesture-gated unmute); `localStorage` state seeding; REST polling of a public API (Lanyard) with error-ladder UX; dual pointer handling (mouse + touch everywhere, `pointer: coarse` detection); iOS `playsinline` video; asset-first art direction (GIF badge economy, custom TTF, mp4 ambience, mp3 soundtrack, bespoke `custom_cursor.png`).

#### Engineering patterns demonstrated
- **Class-layered atmospherics**: theme = body class + CSS variable + overlay z-index shuffle, giving five looks from one shared media set — cheap content, high perceived variety.
- **Gesture-gate pattern**: the start screen converts browser autoplay restrictions into a deliberate "entrance ritual" feature.
- **Typewriter framework thinking**: one reusable string-slicing engine instantiated for tab title, name, and bio carousel with per-instance cadence and glitch behavior.
- **Defensive fetch UX**: explicit handling of success, HTTP error, `user_not_monitored`, and offline-ish failures with copy rather than blank states.
- **Self-aware iteration residue**: unused sheets (style.css), unreferenced assets (LAZZER.ttf, Retro Gaming font, github.ico), a never-defined `cursorTrailEffect` wrapped in try/catch, and the `golang-bar` id — a complete archaeology of the page's build history in the code itself.

#### 6 résumé-ready bullets
- Designed and shipped **darkyy.xyz**, a self-coded personal bio/presence card with a cinematic dark aesthetic — looping video stage, glassmorphism profile card, custom image cursor, and animated badge shelf — using pure HTML/CSS/JS (no framework).
- Implemented a **GSAP-powered interaction system**: click-to-enter gate with audio unlock, card entrance and 3D perspective tilt, five-theme ambience engine with video crossfade, and animated skill-bar swap views.
- Built a **custom typewriter engine** instantiated across the browser tab title, profile name, and rotating bio carousel, with randomized glitch effects and blinking carets.
- Integrated **live Discord presence** via the Lanyard REST API with a 15s poll and friendly fallback UX for unmonitored users — the only method he designed for a real-time API-coupled static site.
- Engineered audio/glass **UX controls** (volume + transparency sliders, five per-theme audio players, screenshot mode stripping card chrome at zero opacity) and a fully mouse/touch dual-path interface with `pointer: coarse` detection.
- Managed the **asset production pipeline** end-to-end: fonts, background video, soundtrack, nine badge GIFs, icon set, and custom cursor at 25 repo files, deploying to a custom domain with a Vercel alpha slot for staging.

#### Limitations / future work
Vanity metrics ("182,309 views") are fabricated in localStorage rather than real counts — fine for the persona, misleading as data; the badge taxonomy is decorative theater; `style.css` (775 lines), `LAZZER.ttf`, the Retro Gaming font and `github.ico` ship unused; `cursorTrailEffect` and `hasUserInteracted` are dead code; the touch handler animates skill bars to different values (87/45/30) than the desktop path (99/95/70); no SEO/meta, favicon, analytics, or keyboard accessibility; all intervals continue forever.

#### Maturity assessment
**Finished small-scope production artifact**: deployed to a personal custom domain (darkyy.xyz) with a Vercel alpha slot behind it, zero runtime errors on the happy path, and a total ecosystem cost of two commits. Within the dossier it plays the "pure designer" card — where Chiku proves product engineering and Roasting-Website proves full-stack architecture, darky proves front-end art direction, motion design, and the ability to ship a memorable experience with nothing but the browser and a CDN.
