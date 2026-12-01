# Pixel Crypt

A landscape, Minecraft Dungeons-style pixel dungeon crawler that runs in the browser. Single static page, no build step, no dependencies.

## Play locally
Open `index.html` in any modern browser.

## Put it on GitHub Pages
1. Create a new GitHub repository.
2. Upload **all files in this folder** (`index.html` must be at the repo root).
3. Go to **Settings > Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a minute your game is live at `https://<your-username>.github.io/<repo-name>/`.

Command-line version:
```
git init && git add . && git commit -m "Pixel Crypt"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Controls
| Action | Keys | Touch |
|---|---|---|
| Move | WASD / Arrows | D-pad |
| Sword | Space / J | sword button |
| Bow | I | arrow button |
| Special | K | star button |
| Dodge roll | L / Shift | roll button |
| Mute / unmute | M | speaker button (top right) |
| End run | Esc | - |

Phones: hold the device in landscape.

## Content
- **12 heroes**, each with one special: Yuki (Frost Nova), Violet (Arcane Bolt), Pip (Mend), Grum (Stone Guard), Ember (Dash Slash), Brak (Ground Slam), Lumen (Quick Step), Azur (Wind Gust), Rook (Shield Bash), Nyx (Shadow Step), Sol (Fire Burst), Thorn (Triple Shot).
- **7 mobs**: Rotter, Bone Archer, Fuse Bomber, Skitter, Goo Cube, Hexer, and the Colossus boss every 5th room.
- **Accounts, quests and leaderboard**: register/login or play as guest; 11 quests that pay gold; top-10 leaderboard.

## Shop
Gems collected during a run are banked as gold when the run ends, and quests pay gold too. Spend it in the **Shop** tab on permanent, per-account stat upgrades (5 levels each, price rises per level): Vitality (+1 heart), Power (+20% damage), Swiftness (+5% speed), Focus (-8% special cooldown), Fortune (+20% bonus gem chance) and Resilience (+0.15s invincibility after a hit).

## Audio and effects
Music and sound effects are synthesized live with the Web Audio API (no audio files). The soundtrack is a driving 150+ BPM loop that adds layers as you go deeper and speeds up for boss rooms. Every hero special has its own sound and visual effect. Browsers only allow sound after a click or key press, which happens when you start a run.

## About the database
Data lives in the browser's `localStorage` through the small `DB` object near the top of the script (`DB.get` / `DB.set`). Accounts store salted PBKDF2-SHA256 password hashes. Because GitHub Pages is static, accounts, quests and the leaderboard are per browser and per device. For shared online accounts and a global leaderboard, replace `DB` and the `auth()` function with calls to a backend such as Supabase or Firebase.

## Credits
All character and mob names are original. Everything is drawn in code, so there are no image or audio files.
