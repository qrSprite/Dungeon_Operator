# Dungeon Operator

A text-based roguelike that runs entirely in your browser. One HTML file, no build step, no dependencies.

You play **Operator the Novice** (`@`). Explore labyrinth sectors and big dungeon floors, fight monsters, open chests, map your path with scrolls and spend your gold on upgrades.

## Play

- **Online:** enable GitHub Pages (see below) and open the link.
- **Locally:** open `index.html` in any modern browser.

## Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Move (hold to keep walking) | Pad `^ v < >` | Arrow keys or `h j k l` |
| Attack | `(A)` | `a` or Space |
| Take stairs | `(B)` while standing on `>` | `>` |
| Wait a turn | none | `.` |
| Map | `• - -x` button | `m` |
| Shop | `$ ->` button | none |
| Restart / sound | `[RESET]` / `<))` `</)` | none |

## How it works

- **Sectors (`]`)** are mazes. Walk into the `]` door in the outer wall to reach the next sector. The `[` behind you is where you came in and can't be opened.
- **Stairs (`>`)** lead to a new floor. Even floors are big dungeon rooms with more monsters, and you arrive on the `<` directly below the stairs you took.
- **Sight** is limited to about 10 rows and fades with distance. Everything outside it is black.
- **Items:** `$` gold, `%` food, `*` gem, `?` mapping scroll, `+` chest (gold, food, healing potion or scroll).
- **Mapping:** each scroll records about 1/8 of a level's floor as a `-` and `|` trail while you walk. Open the map any time. Mapping stops when you run out of scrolls.
- **Monsters:** `r` rat, `j` jackal, `k` kobold. Press `(A)` to attack, since walking into one only blocks you.
- **Shop:** healing, max HP, sword and armor upgrades, paid with the gold you find.
- **Turns:** monsters act once for every action you take, and you heal 1 HP every 12 turns.

## Publish on GitHub Pages

1. Create a new repository and add `index.html` and `README.md` to the root of the `main` branch.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. After a minute the game is live at `https://<your-username>.github.io/<repository-name>/`.
