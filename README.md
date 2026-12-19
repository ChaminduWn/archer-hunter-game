# Archer Hunter

Archer Hunter is a 2D mobile archery defence game built with HTML5, JavaScript, and the Canvas API. Choose a hero, defend your base from waves of land, sea, and sky creatures, and progress through a colourful campaign by aiming, shooting, and managing special arrows.

The game is designed for touch screens but also works in a desktop browser. It can be played as a web app/PWA or packaged for Android and iOS with Capacitor.

## Features

- Drag-to-aim bow controls with a dotted trajectory preview.
- Ten campaign levels across land, sea, sky, and a final mixed world.
- Five heroes: Stickman, Knight, Ninja, Princess, and Hunter.
- Seven arrow types, enemy tiers, and boss encounters.
- Base defence, score bonuses, three-star results, coins, and level unlocks.
- Endless mode, daily rewards, daily missions, achievements, hero unlocks, and arrow upgrades.
- Pause/resume controls, sound settings, local save data, responsive layout, and offline support.

## How to play

1. Choose a hero and an unlocked level.
2. Touch or click the game area and drag backward to pull the bow. A longer pull produces a faster arrow.
3. Release to shoot and stop enemies before they reach your base.
4. Select arrows using the buttons below the game. Normal arrows are unlimited; special arrows are limited per level.
5. Defeat every enemy before base health reaches zero.
6. Tap the bottom-right pause button. On desktop, `P` or `Escape` also toggles pause.

## Game content

### Campaign levels

| Levels | World | Enemies | Boss | Base |
|---|---|---|---|---|
| 1–3 | Land | Wolf, spider, boar | Stone Giant (level 3) | Gate |
| 4–6 | Sea | Piranha, shark, crab | Kraken (level 6) | Ship |
| 7–9 | Sky | Bat, griffin, storm bird | Storm Titan (level 9) | Tower |
| 10 | Mixed | Land, sea, and sky creatures | Dragon | Castle |

Levels unlock one at a time, and completed levels award one to three stars based on remaining base health.

### Enemy tiers

- **Small:** one normal arrow.
- **Strong:** two normal arrows.
- **Elite:** three normal arrows.
- **Boss:** large health bar and heavy base damage.

### Arrows

| Arrow | Effect | First available |
|---|---|---|
| Normal | Unlimited standard arrow | Level 1 |
| Fire | Burns nearby enemies | Level 1 |
| Black | Large blast that can hit up to five enemies | Level 1 |
| Triple | Fires three arrows in a spread | Level 1 |
| Poison | Damage-over-time cloud | Level 2 |
| Freeze | Freezes up to five enemies | Level 4 |
| Lightning | Chains between up to four enemies | Level 7 |

Special arrows are limited per level. Arrow effectiveness changes by world, with stronger damage in the matching world.

### Progression and extra modes

- Earn coins from victories, enemy defeats, achievements, daily rewards, and missions.
- Unlock heroes and improve starting special-arrow quantities in the shop.
- Complete achievements including boss victories, three-star levels, and the campaign.
- Play endless mode to survive waves and save your best five scores on the device.
- Progress is stored locally in the browser using `localStorage`.

## Project structure

```text
archer-hunter-app/
├── www/
│   ├── index.html           # Game UI, Canvas rendering, and game logic
│   ├── manifest.webmanifest # PWA metadata
│   ├── sw.js                # Offline service worker
│   └── icon-*.png           # App icons
├── assets/                  # Packaging assets
├── .github/workflows/       # Automated Android APK build
├── capacitor.config.json    # Capacitor app configuration
└── package.json             # Build dependencies and scripts
```

## Screenshots

### Main menu

![Archer Hunter main menu](assets/screenshots/menu.png)

### Land gameplay

![Archer Hunter land gameplay](assets/screenshots/land-gameplay.png)

### Sea gameplay

![Archer Hunter sea gameplay](assets/screenshots/sea-gameplay.png)

### Victory screen

![Archer Hunter victory screen](assets/screenshots/victory-screen.png)

## Android APK, no Android Studio (easiest)
1. Make a free GitHub account and create a new repository.
2. Upload everything in this folder (keep the .github folder).
3. Open the repository's Actions tab, run "Build Android APK", wait a few minutes.
4. Open the finished run, download "archer-hunter-apk", unzip, copy app-debug.apk to your phone and install it (allow "install unknown apps").

## Android APK on your computer
Install Node.js 20 and Android Studio, then:
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
For landscape, add android:screenOrientation="landscape" to the <activity> tag in AndroidManifest.xml.

## iOS (needs a Mac with Xcode)
    npm install
    npx cap add ios
    npx cap sync ios
    npx cap open ios
In Xcode choose your Apple ID team, set landscape in Deviceorientation, plug in your iPhone and press Run.
A free Apple ID installs for 7 days; the App Store needs a paid Apple Developer account.

## No store needed: install from the browser (PWA)
Host the www folder on any HTTPS site (GitHub Pages, Netlify). On Android open it in Chrome > menu > Install app. On iPhone open in Safari > Share > Add to Home Screen.

## Before publishing
Change appId in capacitor.config.json to your own, for example com.yourname.archerhunter.
Optional icons: npm i -D @capacitor/assets, then npx capacitor-assets generate (uses assets/icon-only.png).
