Flappy Bird – HTML5 port of the Android project (FlappyB64bitAndroid 1.5.6)
A port of the game logic in GameView (MainActivity.java) to plain HTML5 Canvas / JavaScript, using the original sprites, atlas, fonts and sound files from the Android project. No libraries, no backend, works offline.
Run
Easiest: double-click index.html (works from file://; the game then uses the embedded copy of the assets in js/assets-data.js).
Or serve the folder: python3 -m http.server 8000 and open http://localhost:8000 (loads assets/ directly). Recommended for phones (host it on any static server).
If you change anything in assets/, run python3 tools/build_assets.py to regenerate js/assets-data.js.
Controls
Click / tap / Space / Arrow Up to flap. Enter or Space presses Play / OK on menus. P, Esc or right-click pauses; any tap resumes. The page never scrolls or zooms while playing.
Android → JavaScript mapping
Android
JavaScript
GearslogoActivity (1 s gears.png)
splash in index.html / main.js
GameView fields, applyLayout, rescaleWorld, resetGame, applyTuning, pipes, update*, checkCollisions, gameOver
js/game.js (same method names)
GameView.onDraw and draw*
js/renderer.js
onTouchEvent / onKeyDown
js/input.js
class Pipe, Pipe.Kit
js/pipe.js
extractBitmapsFromAtlas (exact (int)(c*1024) offsets), pipe tint matrix, hue matrix
js/assets.js
SoundPool + res/raw/*.ogg
js/audio.js (Web Audio)
SettingsActivity.DEFAULT_*, SharedPreferences
js/constants.js, js/settings.js (localStorage)
SettingsActivity (+ SettingsPreviewView)
js/ui.js, css/settings.css, js/preview.js (same dark UI, tabs, rows, search, Classic feel, saved setups, About; LIVE preview = silent second game engine)
Score board Activity
js/ui.js openScores() (local only)
Preserved at default settings: 120-fps-normalised physics (gravity 0.10, flap −3.2, pipe speed 1.1 per frame × scale = height/512), frame delta clamped to 1/30 s, bird bob/wing timing, pipe gap (2.2 × bird height), spacing (0.68 × background width), even gap placement, the four-rectangle pipe collision with 10 % bird hitbox padding, score when the pipe's right edge passes the bird, medals at 10/20/30/40, count-up score panel with NEW label and sparkle, crash flash, panel slide, restart/transition fades, random bird colour and day/night each round.
Differences from the Android app (please read)
Not ported: online leaderboard / Firebase, coins, shop, daily challenges, replay recording, weather (rain/storm/lightning and their sounds), golden pipes, upside-down / reverse / jetpack / drunk / autopilot modes, motion blur, fixed-step "original motion" and the Classic-feel preset, anti-cheat. The Score button opens a local board instead.
Settings: the real SettingsActivity layout is reproduced. Rows for features the web engine does not have are left out: weather/lightning, golden pipes, motion blur, drunk/jetpack/upside-down/reverse, fixed-step timing, replays, online leaderboard + Flight Coins (needs a server), key re-binding, vibration sub-options, activity log.
Web additions (js/extras.js): Display tab (color filter, brightness, contrast, color strength, color shift, scanlines, vignette), HUD tab (score size/opacity, score popups, medal progress, flap counter, round timer, gap guide), Rounds tab (auto restart + delay, practice mode, milestone flash + interval), Wind (strength, gust speed) in Physics, Tools tab (fullscreen, fullscreen on first tap, screenshot, your stats), Autopilot, frame rate limit.
More web additions (batch 2): blur, tint + strength, fog, spotlight + size, flash on score; HUD layout/readouts (best, session best, round number, flap rate, clock, height, bird speed, score position, readout side/color/size, gap-guide and progress-bar styling); round time limit, score goal, safe start, bonus pipes, death slow motion, milestone/popup colors and sound; Feel tab (slow motion, tempo wobble, flap cooldown, hold to flap); sound pitch + per-sound switches; vibration strength / on points; System tab (score in tab title, ask before leaving, keep screen awake, speak score, settings size, reduce motion, reset session).
Achievements (js/achievements.js, Settings > Medals and the Score screen): First 10, Score 25 / 50 / 100, and 10 games in a row without quitting (leaving the page or hiding the tab mid-round breaks the streak). Each unlocks a medal with an in-game toast. Nothing unlocks with cheats, practice mode, autopilot or changed scoring on. Progress is kept in localStorage.
Hard mode (Settings > Modes, or All > Start here): fixed rules (your gameplay settings are ignored and greyed out), pipe gap 0.7x, game speed 1.1x, two pipes = one point, "HARD" label, and a separate high score.
Web additions: the on-screen pause button is on by default (Android: off), and a "Round stats" line (how you died, flaps, time) shows above the Game Over panel; turn it off in Settings > Screen > On screen.
Browser equivalents: vibration uses navigator.vibrate (not the Android haptic patterns); the Rate button opens the project URL in a new tab; sparkle glow is a canvas gradient approximating BlurMaskFilter.
JavaScript uses 64-bit floats where Java uses 32-bit, and java.util.Random is replaced by a seedable PRNG, so pipe sequences are not identical to Android for the same seed.
assets/sounds/*.mp3 are conversions of the original .ogg files, used only by browsers that cannot decode Ogg Vorbis.
Tested (headless Chromium via Playwright, desktop http, desktop file://, emulated 390×780 touch phone)
startup/splash, home screen, Play button, Get Ready, tap-to-start, bird movement, pipe generation, scoring (reached 4–5 points with an autopilot driving real input), pipe/ground collision, game over panel, best-score saving, OK restart, sound triggers (29 effects played, none failed to load), touch input, zero console errors / failed requests. Not tested: real Android/iOS devices, Safari, audible sound quality, pixel-for-pixel comparison with the Android app.
Skins, environment and statistics (web-port additions)
Skins (Settings > Skins): 15 bird skins. Four are free, eleven are unlocked by medals (see the Medals tab). Tap a skin to watch it in the LIVE card, then "Use skin". "Default" keeps your Bird tab settings. A skin is a preset of the existing bird colour/tint/rainbow/ghost/trail settings.
Environment (Settings > World > Environment): time of day (Settings / Day / Sunset / Night / Cycle - a smooth day, sunset, night loop using the cycle length), weather (Rain, Snow, Storm with lightning, amount and wind), and backdrop colour themes (Desert, Arctic, Forest, Candy, Mono). Weather and time of day apply when a new round starts. Lightning is off with "Reduce motion". The Weather medal needs a score of 10 with weather on.
Stats (Settings > Stats): games, pipes passed, points, average, play time, flaps, personal records (best, best Hard mode, longest round, most pipes/flaps, last-10 average), how rounds ended, and a score-history graph (last 10 / 30 / all, with average line and best marker). Saved in localStorage; practice-mode rounds are not counted. Not tested on real phones; checked in desktop Chromium only.
Bird species with abilities
Besides the colour skins there are 10 real species with their own sprites (assets/images/<name>bird-{upflap,midflap,downflap}.png, drawn by tools/make_species.py; run tools/build_assets.py afterwards to refresh the file:// copies): Dove, Duck, Owl, Penguin, Eagle, Hummingbird, Parrot, Crow, Toucan, Phoenix. Each has a small ability (e.g. Dove falls slower, Eagle flaps harder, Hummingbird is tiny, Owl shows the gap guide, Penguin slows the pipes). Abilities are ignored in Hard mode. Dove and Duck are free; the rest unlock with medals. A skin takes effect on the next round.
Menu, screens and UI art (assets/ui)
Art: 80 PNGs drawn by tools/make_ui.py (re-run it to rebuild): assets/ui/buttons/{navigation,gameplay,collection,environment,statistics,settings,achievements}, icons, indicators, panels. 2x resolution, transparent, one style. Hover, pressed, disabled and selected states are CSS (css/menu.css), not separate images.
Home (js/menu.js): best score, sound toggle, settings shortcut, Play under the bird, bottom bar with Birds, World, Stats, Medals, Settings.
Screens: Bird Collection (live preview, Previous/Next, Equip/Equipped/Locked, tap the preview to enlarge, rarity and real unlock requirement), World & Environment (live preview; Day, Sunset, Night, Sunrise, Cycle; Clear, Rain, Snow, Storm, Cloudy; Apply), Statistics (cards, history with paging, graphs, records, confirmed reset), Achievements (progress, View details, Claim reward equips the reward bird).
Gameplay: Pause button top-right; pause menu (Resume, Restart, Home); game over keeps the original panel with Restart, Home, Stats buttons.
Skins, environment, statistics and medals were moved out of Settings. Settings keeps all its other pages and saved values.
Generated but not placed (the Settings screen already has its own controls, there is no music in the game): reset/save/import/export/search/expand/collapse buttons, Select Bird, Select Environment, Unlock, Continue, Retry, Achievement Details, and the music, haptics, weather, graphics, accessibility, display, performance icons.
Tested in desktop and phone-size Chromium and from file://. Not tested on real phones.
Worlds (game modes)
Classic is the default. Press Worlds on the home bar (or the "WORLD:" chip under Play) to pick another world, then Play. Each world below locks the gameplay settings to their defaults (like Hard mode), has its own best score, and is recorded in Statistics (history shows the world name, Records shows each world's best). Abilities of bird skins are off in these worlds.
Hard (existing): tighter pipes, 2 pipes = 1 point.
Nightmare: night + storm, small circle of light, fog, tighter gaps, pipes start moving at 4 points.
Survival: a new stage every 5 points (faster pipes, smaller gaps, to stage 12), with a STAGE banner.
Time Attack: 60 seconds and 2 extra lives; the round ends when the timer reaches zero. Medals are not awarded (timed rounds).
Reverse Gravity: gravity flips every 6-10 seconds (first flip after 8 s) with a red flash warning 1.2 s before.
Precision: narrow gaps, slightly heavier bird, "PERFECT" and STREAK counter for passing through the middle of the gap.
Boss Challenge: 4 phases (Gatekeeper, Warden, Titan, Final Form) at 0/10/20/30 points with growing speed, smaller gaps and moving pipes; reach 40 to win. New art: assets/ui/buttons/navigation/worlds_button.png and assets/ui/buttons/worlds/* (one tile per world, Select/Selected). The old "World" home button is now called Sky (time of day and weather).
Weather rendering
Rain and snow are two seamless textures (assets/images/weather_rain.png, weather_snow.png, drawn by tools/make_weather.py) scrolled in 1-3 layers (amount slider picks the layer count and strength, wind slants and pushes them). No particles, so the screen is full of rain or snow and stays smooth. Cloudy still uses a few drifting clouds.
Core game, progression and Android (web-port additions)
Core
js/music.js: a short looping tune made with Web Audio (no audio file). Music toggle on the home screen and in Settings > Sound (with a volume slider). It is quieter on menus, paused, and silent when the tab is hidden.
Help screen ("?" on the home screen): goal, controls, worlds, progression, and install instructions.
Progression (js/progress.js, saved in localStorage key flappybird.progress.v1)
XP and levels: each finished round gives XP (score x3 + pipes + 5; x1.5 in Hard and Worlds). Level N needs 100 + 50(N-1) XP.
Coins: about 1 per point (x1.5 in Hard/Worlds), level-up bonus 25 x level, medal claims (50/100/200/400 for bronze/silver/gold/platinum), daily challenges (30-80).
Three daily challenges, the same for everyone on a given date (score in one game, pipes or games, finish a round in a given world). Shown on the Medals screen, claimed with the claim button.
Spend coins in the Bird Collection to unlock a locked bird early (150/300/600/1200 by medal tier). The achievement still unlocks it for free.
Nothing is earned with practice mode, autopilot, no-clip, score multiplier, slow time, bonus lives or other assists.
Android / PWA
manifest.webmanifest, icons in assets/icons, and sw.js (offline cache of every file). Needs http(s), not file:// (the game itself still runs from file://).
Install button in the Help screen when the browser offers it; fullscreen, portrait.
Back button: closes dialogs, screens and Settings; pauses and resumes during play; leaves the app only from the home screen.
Share button on game over (system share sheet, or copies to the clipboard).
Regenerate icons, manifest and service worker with python3 tools/make_pwa.py after changing any file.
Not tested: only desktop Chromium (including a phone-sized window and offline mode). It has not been run on a real Android phone or installed from Chrome there.
Audit (latest round)
Checked automatically in desktop Chromium:
All 166 settings: every one rejects invalid values (NaN, null, objects, huge numbers, wrong types) without throwing or changing type; a changed value survives a reload.
Every setting has a control (Settings, Environment screen or Worlds screen) and is read by game code.
Hiding the tab while playing pauses the game and silences the music; stats are saved on hide; no console errors; no broken images; works offline and from file://.
No APK was built. This environment has no Android SDK and no network access, so an APK could not be built or installed here. The project is a web app; to make an APK, wrap this folder with Capacitor or Bubblewrap (TWA) on a machine with the Android SDK, or install it from Chrome as a PWA.
