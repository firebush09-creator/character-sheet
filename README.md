# Interactive RPG Character Sheet

Standalone, self-contained interactive character sheet pre-loaded with:
- **Michael Orr** (War-caster, Lv 5)
- **Chad Wasmer** (Ranger, Lv 5)
- **Cale Eppenauer** (Warrior, Lv 5)
- **Aaron Craig** (Guardian, Lv 5)

## Features
- Live stat-to-vital scaling (**+5 Health per Might**, **+1 Stamina per Agility**, **+1 Mana per Willpower**)
- Full editable text and numeric steppers for stats, vitals, regen, skills, class abilities, gear, set bonuses, weapons, and inventory
- All 10 gear enchantments (**Swift**, **Stat mod**, **Tough**, **Regenerate**, **Elemented**, **Precision**, **Barbed**, **Siphon**, **Hp/Stamina/mana mod**, **Improved Critical**) with rarity caps
- Interactive dice roller, active food/buff toggle, set bonuses, light/dark theme toggle
- **GitHub Party Sync:** Everyone opening the live site automatically loads `all-characters-sheets.json` from this repo (on page load and when returning to the tab).

## Publishing Changes (GM)
Click the **Synced / Unpublished** pill in the top bar (or **`⋮` → GitHub Sync**):
1. **Direct / Auto-publish:** Paste a fine-grained GitHub token scoped only to `firebush09-creator/character-sheet` (**Contents: Read and write**). The token stays strictly in your browser's `localStorage`—never committed or shared. Click **Publish Now to GitHub** or enable **Auto-publish edits (4s after editing)**.
2. **Manual Upload (no token):** Click **Download `all-characters-sheets.json`** and upload it to replace `all-characters-sheets.json` on `main`.

Players see your updates ~30–60 seconds after a push (when refreshing or clicking **Check for Updates**).
