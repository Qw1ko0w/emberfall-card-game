[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Qw1ko0w/emberfall-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Qw1ko0w/emberfall-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

# EMBERFALL — A Solo Card Battler

An original single-player card game that runs entirely offline in a desktop
browser. No downloads, no accounts, no external assets — every card, creature,
and background is drawn with CSS/SVG/canvas inside one self-contained file.

Built for the make.fun bounty **"Make the best card game"**:
https://make.fun/bounty/best-card-game-20261218-0000


## How to run

Open `game/index.html` in any modern desktop browser (double-click it, or
serve this folder with any static file server). That's it — the game is fully
offline and loads nothing from the network.

## The game

You are the Ember Knight. Three foes stand between you and the dawn:

1. **Cinder Imp** (36 HP) — a warm-up with a mean streak.
2. **Ash Revenant** (54 HP) — charges up devastating blows; watch its hand.
3. **The Emberlord** (82 HP) — hits hard and armors up. Bring your best deck.

### Rules

- Each turn you draw **5 cards** and gain **3 energy**. Click a card to play it
  (or press number keys 1–9; Space/Enter ends your turn).
- The foe holds its own **hand of cards**, fanned face-down above it. The card
  it will play on its coming turn is **face-up** — its intent: attack (with
  the damage value), Block, or charging a huge blow. Plan your **Block**
  before it strikes; Block fades at the start of your turn.
- **Burn** damages the foe at the start of its turn, then shrinks by 1.
- **Strength** permanently boosts every attack card you play.
- After each wave you **draft 1 of 3** new cards into your deck and heal 8 HP.
  The card pool has 14 draftable cards across rare/epic/legendary tiers —
  Flame Arc, Phoenix Heart, Inferno, Overcharge, Kingsfall, and more.
- If your HP hits 0 the run ends. Clear all three waves to win.
- **Score** rewards damage dealt (×10), waves cleared, HP remaining, and fast
  victories, so there's always a reason to run it back and beat your best.

### Features

- Title screen, how-to-play panel, battle table showing **both hands** (your
  fanned hand with readable costs/values, and the foe's face-down hand with
  its next card revealed), score / lives (HP) / energy / draw & discard
  piles, card-draft screen, and victory/defeat screens with a full stat
  breakdown.
- 18 unique cards with rarity frames (common / rare / epic / legendary),
  cost gems, and hand-drawn SVG card art.
- Animated hand fan with hover zoom, card-flight effects, floating damage
  numbers, screen shake, hit flashes, and a drifting ember particle field.
- Fully deterministic rules engine, reshuffling discard pile, 10-card hand cap.

## Files

- `game/index.html` — the entire game (inline CSS + JS, zero dependencies).
- `screenshots/` — title, battle (both hands, score/HP, card costs),
  victory, and defeat screens, rendered from the real game.
- `main.ts`, `vendor/makefun-game.ts` — make.fun dossier program and kit
  library; added from the official starter kit at submission time (see
  `SUBMISSION-CHECKLIST.md`).

## License

MIT — see [LICENSE](LICENSE).
