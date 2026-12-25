# Hoshino Card Game Pocket (ホシポケ) — Simplified Chinese Localization Userscript

[简体中文](README.md) | [English](README_EN.md)

A free, open-source Tampermonkey userscript that provides Simplified Chinese localization and an external battle translator for the fan-made *Blue Archive* web card game **Hoshino Card Game Pocket (ホシノカードゲーム ポケット)**, optimized for Mobile Edge and desktop browsers.

> Original Game URL: <https://mistelgoods.com/hoshipoke/>  
> Developed with the assistance of **Gemini Neon**.

---

## Download & One-Click Install

With a userscript manager (Tampermonkey / Violentmonkey / ScriptCat) installed, click the link below to install or download the script:

- **One-Click Install / Direct Download**: [Install hoshipoke-zh-cn.user.js](https://raw.githubusercontent.com/xiaomu114514/hoshipoke-zh-cn/main/hoshipoke-zh-cn.user.js)
- **View Source**: [hoshipoke-zh-cn.user.js](hoshipoke-zh-cn.user.js)

---

## Features

1. **Comprehensive UI, Tutorial & Story Localization (Zero Gameplay Interference)**
   - Translates menus, buttons, all 6 tutorial chapters, pre/post-battle character scenes, home-screen character dialogues, missions, shop/gacha, deck builder, Trial Tower, Ranked/Room matches, replays, and settings.
   - Never mutates internal `window.CARD_DB` game logic data or save keys, keeping battle rules, AI heuristics, and save data 100% intact.
2. **External Battle Translator, Single-Card Peek & Effect-Trigger Popup**
   - Peeking or zooming any single hand/field card during battle (`#handpeek` & `.bzoom`) automatically displays its complete Chinese card translation at the top (with live Memorial Lobby flip sync).
   - When a card ability triggers or prompts during battle, a draggable card-effect popup automatically displays the full Chinese effect and hides automatically once finished.
   - Tap the floating `译` button to open the 3-tab external drawer:
     - **Active Cards (`本局卡牌`)**: Tap any individual hand or field card chip to view that single card's translation cleanly (or toggle "Expand All").
     - **Live Feed (`实时播报`)**: Translates active prompts, modal/tutorial text, and recent battle log entries (with optional original Japanese text comparison).
     - **Card Dex (`全卡图鉴`)**: Built-in searchable Chinese encyclopedia of all 63 cards.
   - You can also disable inline DOM translation in settings to use the script purely as an external translation box while keeping the original Japanese game screen untouched.
3. **Unified Simplified Chinese Font Rendering**
   - Sets `lang="zh-CN"` and overrides the game's embedded Japanese font CSS variables so Simplified Chinese characters render with consistent stroke weight and glyph style.
4. **Direct Play in Mobile Edge Browser Tabs**
   - Automatically bypasses the "Add to Home Screen (PWA)" gate so you can play directly inside a regular Mobile Edge tab where Tampermonkey extensions remain active.
5. **Built-in Chinese Rulebook Quick Reference**
   - Summarizes game rules, class triangle, costs, Memorial Lobby, Style Change, and Bullet/Load mechanics since the original rulebook pages are baked into Japanese image files.

---

## How to Use

### Mobile Edge (Recommended)

1. Install **Microsoft Edge** on your phone.
2. Open Edge menu → **Extensions** → install **Tampermonkey**.
3. Open the **[One-Click Install link](https://raw.githubusercontent.com/xiaomu114514/hoshipoke-zh-cn/main/hoshipoke-zh-cn.user.js)** in Mobile Edge and tap **Install** when Tampermonkey prompts you.
   - Alternatively, download `hoshipoke-zh-cn.user.js`, open the Tampermonkey Dashboard, and import the file or paste its contents into a new script.
4. Visit <https://mistelgoods.com/hoshipoke/> directly in a normal Mobile Edge tab to start playing.

### Desktop Browsers (Edge / Chrome / Firefox)

1. Install **Tampermonkey** or **Violentmonkey**.
2. Click the **[One-Click Install link](https://raw.githubusercontent.com/xiaomu114514/hoshipoke-zh-cn/main/hoshipoke-zh-cn.user.js)** and confirm installation.
3. Open <https://mistelgoods.com/hoshipoke/> to play directly in your browser.

### On-Screen Controls

- **`汉` Floating Button**: Opens settings to toggle inline translation, external battle box, effect-trigger popup, unified SC font, PWA gate bypass, rulebook quick reference, and the About dialog.
- **`译` Floating Button**: Opens the external battle translator drawer (single-card picker / expand all / Live Feed / Card Dex).
- **Single-Card & Effect-Trigger Popups**: Automatically display complete Chinese card effects when peeking a single card or when a card ability activates; drag the title bar to reposition or tap `×` to dismiss.

> Note: This tool was created primarily for personal use. Compatibility across all devices, browsers, or future game updates is not guaranteed, updates are infrequent, and ongoing maintenance is not promised—feel free to use it if you find it helpful.

---

## Author & Contact

- **Author**: 小木 (Xiaomu)
- **Bilibili**: [小木zy](https://space.bilibili.com/294903274)
- **X (Twitter)**: [@xiaomu_114514](https://x.com/xiaomu_114514)
- **GitHub**: [xiaomu114514](https://github.com/xiaomu114514)
- **Development Note**: Created with the assistance of **Gemini Neon**.

---

## Acknowledgements & Disclaimer

### Acknowledgements

Sincere thanks to circle **CLOCKDRAW** and creator **Mistel ([@kenzenmistelsub](https://x.com/kenzenmistelsub))** for creating **Hoshino Card Game Pocket (ホシノカードゲーム ポケット)**, a wonderful fan-made *Blue Archive* card game. Please support the original creators!

### Disclaimer

1. This project is an unofficial, free, open-source localization helper script created by a fan. It is **not** affiliated with, endorsed by, or connected to *Blue Archive* official rights holders, circle **CLOCKDRAW**, or creator **[@kenzenmistelsub](https://x.com/kenzenmistelsub)**.
2. This repository contains only the open-source userscript and documentation. It **does not host or redistribute any game source files, artwork, or audio assets**. All rights to the game belong to their respective owners.
3. The script operates strictly on the browser presentation layer and external overlay. It does not alter core game rules or save formats, provides no cheats or automation, and collects zero user data.
4. Released under the MIT License for free non-commercial use. Any commercial resale or paid redistribution is strictly prohibited. Use at your own discretion.
5. **Takedown / Removal Request**: If **[@kenzenmistelsub](https://x.com/kenzenmistelsub)**, **CLOCKDRAW**, or any relevant rights holder finds this tool inappropriate or wishes for it to be removed, please contact me via **[Bilibili (小木zy)](https://space.bilibili.com/294903274)**, **[X (@xiaomu_114514)](https://x.com/xiaomu_114514)**, or a **GitHub Issue**, and I will promptly take down and delete this repository and script upon verification.
