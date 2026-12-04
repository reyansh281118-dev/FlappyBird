Flappy Bird — HTML5 Project
A browser-based version of Flappy Bird, built with HTML, CSS, JavaScript, and Python tools.
The project recreates the Android game's core gameplay in HTML5 Canvas and JavaScript. It uses the project's original sprites, image atlas, fonts, and sound assets.
No JavaScript libraries are required.
No backend is required.
The game can run offline.
It can be hosted as a static website.
It can be installed as a PWA in supported browsers.
1. Project at a glance
Part
Technology
Purpose
Game page
HTML
Loads the game
Game logic
JavaScript
Physics, pipes, scoring, collisions, and game states
Graphics
HTML5 Canvas + JavaScript
Draws the bird, pipes, backgrounds, and effects
Interface
HTML, CSS, JavaScript
Menus, settings, screens, and HUD
Asset tools
Python
Generates and prepares images and game assets
Offline support
Service Worker
Caches files for offline use
Saved data
Browser localStorage
Stores settings, scores, progress, and statistics
2. How to run the game
Option A — Open the HTML file
Extract the project ZIP.
Open the project folder.
Open index.html in a browser.
The game includes an embedded asset copy for file:// use.
Option B — Run a local server
This is the recommended method when testing the project through a local server.
Open a terminal in the project folder.
Run:
python3 -m http.server 8000
Open this address in your browser:
http://localhost:8000
On a phone, the project can also be hosted on a static web server and opened through its website URL.
Rebuild embedded assets
If you change files inside assets/, regenerate the embedded asset file:
python3 tools/build_assets.py
3. Controls
Action
Control
Flap
Tap, click, Space, or Arrow Up
Play / confirm
Enter or Space
Pause
P, Escape, or right-click
Resume
Tap or use the pause menu
The game prevents the page from scrolling or zooming during gameplay.
4. Main project structure
The project is divided into the game page, JavaScript modules, stylesheets, assets, and Python tools.
FlappyBirdHTML/
│
├── index.html
├── README.md
├── manifest.webmanifest
├── sw.js
│
├── css/
│   ├── settings.css
│   └── menu.css
│
├── js/
│   ├── main.js
│   ├── game.js
│   ├── renderer.js
│   ├── input.js
│   ├── pipe.js
│   ├── assets.js
│   ├── audio.js
│   ├── music.js
│   ├── constants.js
│   ├── settings.js
│   ├── ui.js
│   ├── preview.js
│   ├── menu.js
│   ├── extras.js
│   ├── achievements.js
│   ├── progress.js
│   └── assets-data.js
│
├── assets/
│   ├── images/
│   ├── sounds/
│   ├── icons/
│   └── ui/
│
└── tools/
    ├── build_assets.py
    ├── make_species.py
    ├── make_ui.py
    ├── make_weather.py
    └── make_pwa.py
This is a high-level structure. Some folders contain additional files and subfolders.
5. JavaScript modules
File
Responsibility
main.js
Starts the application and manages the splash screen
game.js
Main game logic, physics, pipes, collisions, scoring, and game-over state
renderer.js
Draws gameplay and visual effects
input.js
Handles touch, mouse, and keyboard input
pipe.js
Pipe objects and pipe behaviour
assets.js
Loads and prepares images and sprite data
audio.js
Sound effects using Web Audio
music.js
Generates the looping background tune
constants.js
Default values and shared constants
settings.js
Settings storage and management
ui.js
Settings screens, score screen, and interface functions
preview.js
Runs the live settings preview
menu.js
Home screen and navigation
extras.js
Additional gameplay, display, and HUD options
achievements.js
Achievement conditions and unlocks
progress.js
XP, levels, coins, and daily challenges
assets-data.js
Embedded assets used when opening the game through file://
6. Python tools
Python is used to generate and prepare project assets. These scripts support the JavaScript game; they do not replace the browser game engine.
Script
Purpose
tools/build_assets.py
Rebuilds the embedded asset data
tools/make_species.py
Generates bird species artwork
tools/make_ui.py
Generates menu and interface artwork
tools/make_weather.py
Generates rain and snow textures
tools/make_pwa.py
Regenerates PWA icons, manifest, and service-worker files
Run a tool from the project folder. For example:
python3 tools/make_ui.py
python3 tools/build_assets.py
After changing source assets, rebuild the embedded asset data so the file:// version stays updated.
7. Gameplay features
Core gameplay
Bird movement and flap physics
Pipe generation and collision detection
Score counting and saved best score
Medals at score milestones
Game-over screen and restart flow
Random bird colours and day/night backgrounds
Pause and resume controls
Sound effects and visual feedback
The default gameplay is tuned to reproduce the Android version's general movement and scoring behaviour.
Bird collection
The project includes 15 colour skins and 10 bird species.
The species are:
Dove
Duck
Owl
Penguin
Eagle
Hummingbird
Parrot
Crow
Toucan
Phoenix
Some birds have special abilities. For example, some fall more slowly, flap more strongly, or affect pipe speed. These abilities are disabled in Hard mode and the special worlds.
Worlds and game modes
Mode
Description
Classic
Standard Flappy Bird gameplay
Hard
Smaller gaps, faster gameplay, and two pipes per point
Nightmare
Night and storm effects, fog, tighter gaps, and moving pipes
Survival
Difficulty increases through stages
Time Attack
A 60-second round with two extra lives
Reverse Gravity
Gravity changes direction during the round
Precision
Narrow gaps and a streak for accurate passes
Boss Challenge
Four phases with increasing difficulty
World modes use their own rules and high scores. Their settings are locked while playing that world.
Environment
The environment options include:
Day, sunset, night, and cycle
Rain, snow, storm, and cloudy conditions
Background colour themes such as Desert, Arctic, Forest, Candy, and Mono
Adjustable weather amount and wind
Weather and time-of-day changes apply when a new round starts.
Statistics and achievements
The Statistics screen can track:
Games played
Pipes passed and points scored
Average score
Total play time and flaps
Personal records
How rounds ended
Score history and averages
Achievements include score milestones and gameplay milestones. Progress is stored in browser localStorage.
Progression
The progression system includes:
XP and player levels
Coins
Daily challenges
Medal rewards
Bird unlocks
Progress is saved in the browser under:
flappybird.progress.v1
Practice mode and certain assists do not award progression rewards.
8. Settings and customisation
The project includes a large settings system for gameplay, appearance, sound, controls, and the HUD.
Examples include:
Bird appearance and effects
Pipe appearance
World and environment options
Physics and gameplay tuning
Game modes
Audio controls
HUD layout and readouts
Round settings
Accessibility options
Advanced controls
Performance and system options
Some settings are disabled in modes that use fixed gameplay rules.
9. Android and PWA support
The project includes PWA-related files:
manifest.webmanifest
sw.js
Icons inside assets/icons/
The service worker caches project files for offline use.
To regenerate PWA assets after changing files, run:
python3 tools/make_pwa.py
The install option appears only when the browser supports PWA installation. PWA installation requires the project to be served over HTTPS or localhost; it does not work from a plain file:// URL.
Important: This project is a web app. An APK has not been built. To create an Android APK, the web project must be packaged using a tool such as Capacitor or Bubblewrap, with the required Android build environment.
10. Android version comparison
The project ports the core Android gameplay to JavaScript, but it is not a complete copy of every Android feature.
Android-to-JavaScript mapping
Android component
Web project equivalent
GearslogoActivity
Splash screen in index.html and main.js
GameView
js/game.js
GameView.onDraw
js/renderer.js
onTouchEvent / onKeyDown
js/input.js
Pipe / Pipe.Kit
js/pipe.js
Bitmap and atlas processing
js/assets.js
SoundPool
js/audio.js
SettingsActivity.DEFAULT_*
js/constants.js
SharedPreferences
js/settings.js using localStorage
Settings preview
js/ui.js, css/settings.css, and js/preview.js
Score board Activity
Local score board in js/ui.js
Features not ported from Android
The following original Android features are not implemented as Android equivalents in this web project:
Online leaderboard and Firebase
Shop and Flight Coins server features
Replay recording
Daily challenges from an online service
Some original weather effects and sounds
Golden pipes
Some original special gameplay modes
Android-specific vibration patterns
Anti-cheat functionality
The web project has its own additional features, including local progression, extra worlds, statistics, customisation, and display options.
Technical differences
JavaScript uses 64-bit floating-point numbers; Java commonly uses 32-bit floats for these calculations.
The Android random generator is replaced by a seedable JavaScript PRNG.
Browser vibration uses navigator.vibrate, where supported.
Some visual effects are approximations of the Android rendering effects.
Converted MP3 files are provided for browsers that cannot decode the original Ogg files.
11. Testing status
The project was tested in desktop Chromium using Playwright, including:
Desktop HTTP server
Direct file:// opening
A simulated phone-sized viewport
Touch input
Startup and splash screen
Home screen and Play button
Ready screen and gameplay
Bird movement and pipe generation
Scoring and collisions
Game-over and restart
Best-score saving
Sound loading and playback
Offline operation
An automated settings audit also checked all 166 settings for invalid values, persistence after reload, and connection to the relevant controls and game code.
Testing limitations
The project has not been fully tested on:
Real Android devices
Real iPhones or iPads
Safari
Installed Chrome PWA on a physical phone
Pixel-perfect comparison with the Android original
Desktop and simulated mobile testing do not guarantee identical behaviour on every real device.
12. Credits and project notes
This is an HTML5 and JavaScript browser project supported by Python asset-generation scripts.
The game uses the assets included in the project. Check the original asset and project licences before redistributing the assets or publishing a public release.
Project status: Web game / PWA-ready project.
APK status: No APK has been built as part of this project.
