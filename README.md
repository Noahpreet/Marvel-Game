# 🃏 Marvel Strategy Card Game

A 2-player strategy card game that combines **poker-style betting** with **Marvel character power cards** and **team synergy mechanics**. Players draft hidden hands, place bets, and reveal their teams to see whose combined power (plus triggered abilities) wins the pot.

**[▶ Play the live build](https://happy-mango-160486.framer.app/)**

---

## 🎮 How It Works

1. **Draw Hands** — Each player is dealt 5 cards from a 50-card deck.
2. **Field Your Team** — Tap up to 3 cards to field them. Fielded cards stay face-down to simulate a hidden draft.
3. **Place Bets** — Wager chips (5 / 10 / 25) on your team before the reveal.
4. **Reveal & Resolve** — Cards flip face-up, abilities and synergies auto-resolve in sequence, base power totals are compared, and the winner takes the pot.
5. **New Round** — Chip totals carry over across rounds. First player to go broke loses.

No manual scorekeeping — the engine calculates ability triggers, class synergies, and power totals automatically.

---

## 🃏 Deck & Rank Distribution

The deck is built for balance across a 50-card pool:

| Rank | Count | Theme |
|------|-------|-------|
| **S+** | 3  | Game-changers — game-defining, tightly limited |
| **S**  | 10 | Strong but fair |
| **A**  | 15 | Core strategy cards |
| **B**  | 12 | Utility & bluff cards |
| **C**  | 10 | Support / bluff core |

### Example Cards

- **🧤 Thanos (S+)** — Power 11. +3 if your team has 3 different classes.
- **🌀 Scarlet Witch (S+)** — Power 10. Reduces the opponent's total by 2.
- **💥 Hulk (S)** — Power 9. +3 if losing on base power.
- **🐺 Wolverine (S)** — Power 7. Cannot be reduced by enemy abilities.
- **🌿 Groot + 🚀 Rocket Raccoon (A)** — Groot gets +3 if Rocket is on the field.
- **🧬 Deadpool (A)** — Chaotic: randomly applies +/-2.

Every card has a **Power** value, a **Class** (e.g. Tech, Cosmic, Mystic, Mutant), and a unique **Ability** — many of which key off team composition, giving every draft real strategic weight.

---

## ⚙️ Engine Highlights

The resolution engine automatically handles:

- Class-synergy bonuses (e.g. Thanos's 3-class bonus, Jean Grey's Mutant synergy)
- Combo pairs (Groot + Rocket, Captain America + Falcon, Ant-Man + Wasp)
- Debuffs and immunities (Scarlet Witch's reduction, Wolverine's immunity)
- Randomized/chaotic effects (Deadpool, Star-Lord)
- Symmetric-damage effects (Zombie)
- Chip betting and pot resolution across rounds

---

## 🛠️ Tech Stack

- **React** — built as a custom Framer Code Component
- **Framer** — hosting, publishing, and (in progress) landing page interactions
- **Custom game engine** — pure JS logic for hand dealing, ability resolution, and betting, decoupled from rendering
- Card art and UI assets designed independently in **Figma**

---

## 🎨 Assets

All card frames, tier badges, and UI icons are original designs (in progress), built in Figma and exported for use as the game's visual layer, replacing the placeholder emoji icons used in early prototyping.

---

## 🚧 Roadmap

- [ ] Full custom card art (Figma → Framer asset pipeline)
- [ ] Deck-building / drafting phase
- [ ] AI opponent for single-player mode
- [ ] Animated ability resolution sequence
- [ ] Dark-mode variant

---

## 📄 License

Fan project for portfolio/personal use. Marvel characters and likenesses are property of Marvel/Disney; this project is non-commercial.
