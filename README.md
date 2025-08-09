#  Dungeon Adventure

A fully interactive, turn-based dungeon adventure game that runs in your browser with React. Explore rooms, fight monsters, solve puzzles, interact with NPCs, collect loot, and more!

## Features

- Multi-room dungeon with animated minimap
- Turn-based combat and RPG progression
- Inventory management, equipment, potions, and spellbook
- NPCs with quest stubs
- Puzzle/riddle modal for locked doors
- Secrets and interactable environment elements
- Color-coded message log
- Accessible UI, help modal, and responsive layout
- All data/client-side, session-persistent

## Getting Started

1. **Clone or download this repository.**

2. **Install dependencies:**
   ```
   npm install
   ```

3. **Run the app:**
   ```
   npm start
   ```

4. **Open your browser at** `http://localhost:3000` and play!

## Folder Structure

- `src/data/` — Dungeon, player, and game data
- `src/components/` — UI components (minimap, inventory, combat, etc.)
- `src/utils/` — Helper functions (e.g., deep clone)
- `src/App.js` — Main game logic and state (render `<DungeonGame />`)
- `README.md` — This file

## How to Play

- Use the direction buttons to move.
- Fight monsters and use spells in combat.
- Pick up/equip weapons, shields, and potions.
- Click NPCs to interact.
- Solve riddles to unlock new areas.
- Click the minimap to expand/collapse.
- Progress and discoveries are saved in your browser until you close the tab.

---

Enjoy your adventure!
