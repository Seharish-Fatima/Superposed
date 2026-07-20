# ♟️⚛️ Superposed

Every "quantum chess" project on GitHub does the same trick: draw the piece in two places, call it superposition, move on. The physics is a paint job.

> This one plays it for real — the ghost square actually blocks, the capture actually gambles, the collapse actually collapses.

It's chess where your queen can be in two places until someone forces the universe to decide. Usually at the worst possible moment.

🔗 **Live app:** [seharish-fatima.github.io/Superposed](https://seharish-fatima.github.io/Superposed/) — plays in the browser, no install, thanks to WebAssembly.

---

## 🚀 Overview

The AI runs **expectiminimax**, the textbook-correct search algorithm for games with chance nodes — because once measurement is real, minimax alone is the wrong tool.

## 🧠 Why It Exists

Because "superposition" as a chess mechanic usually means nothing more than a sprite drawn twice. If the ghost square doesn't block, doesn't get targeted, doesn't cost you anything real — it's not superposition, it's a sticker. This one makes the physics do actual work.

---

## 🎮 What It Actually Does (no cap)

**Real superposition** — hold `Q` and move: your piece is now 50% moved, 50% stayed. Both squares are genuinely occupied — they block sliding pieces, they can be targeted, they're not decoration. Split a split and you're at 25/25/50, up to four branches, probability mass conserved to the decimal — the engine asserts it.

**Violence collapses the wavefunction** — attack any piece and measurement happens before the capture resolves. A superposed attacker might collapse away and fizzle the whole attack. A superposed defender might collapse out from under you, leaving you conquering an empty square. Every capture against a quantum piece is a bet with posted odds.

**`M` to measure** — force any of your pieces to pick a reality on demand. Sometimes you need your rook to be somewhere.

**Expectiminimax AI** — minimax with chance nodes: at every capture involving superposition, the search enumerates all collapse outcomes with their exact probabilities and averages the subtree values. The AI genuinely reasons about your ghosts — it values a half-real queen at a full queen's worth of threat and prices its own capture attempts by their odds. Depth 3, alpha-beta pruned, ~0.3s per move.

**Win by capturing the king** — no check, no checkmate, and that's not laziness: check is mathematically undefined when the king is in superposition. Which threat? Against which of his realities? The same reason actual Quantum Chess drops check. Your king can hide in two places; the game ends when someone's king is fully captured.

**Runs in the browser** — pygame compiled to WebAssembly via pygbag, deployed as static files on GitHub Pages. Desktop game, zero installs for anyone you send the link to.

---

## 🛠 Project Structure

```
superposed/
├── main.py                 # pygame UI + async game loop (pygbag-compatible)
├── engine/
│   ├── rules.py            # move generation — no pygame, no randomness
│   ├── board.py            # branches, occupancy, measurement, capture outcomes
│   └── ai.py               # expectiminimax with chance nodes
├── assets/DejaVuSans.ttf   # bundled font — chess glyphs render on every OS
└── requirements.txt
```

`engine/` doesn't know pygame exists. It also doesn't know randomness exists during search — `capture_outcomes()` returns every possible collapse with its probability, so the AI explores the full outcome tree deterministically while the actual game rolls dice. Every rule was unit-tested headless before the UI existed, including a full AI-vs-AI game that runs to a real winner.

## ▶️ Run Locally

```bash
pip install -r requirements.txt
python main.py
```

Or skip the setup entirely — it's already live: **[seharish-fatima.github.io/Superposed](https://seharish-fatima.github.io/Superposed/)**

### Controls

Click to select and move · hold `Q` while clicking a destination to split · `M` to measure the selected piece · `R` to restart. You're white; the expectiminimax plays black.

---

## ⚠️ A Real Note on the Rules (there's always a tradeoff)

* **Splits are 50/50.** Real quantum amplitudes are complex numbers; these are probabilities that halve. Unitary evolution this is not — it's the honest classical-probability shadow of the idea, and it's what makes the outcome tree enumerable for the AI.
* **Both pieces measure on a capture attempt.** A design choice, not physics — it keeps every board state's occupancy unambiguous and makes collapse conflicts impossible by construction, instead of resolving them by silently deleting pieces.
* **A fizzled attack still spends your turn.** You gambled on being there. You weren't.
* **No pawn promotion, castling, or en passant** — scoped out, not forgotten. Superposed castling raises genuinely cursed rules questions (which rook? from where?) that deserve their own version.
* **The board font is bundled** because system chess glyphs are a lottery across OSes, and a chess game that renders tofu boxes is not a chess game.

## 🔮 Future Improvements

* Pawn promotion under superposition rules
* Castling and en passant (once the "which rook" question has an answer)
* Configurable AI depth
* Move history / undo

## 👩‍💻 Author

Built by **Seharish Fatima** — because if you're going to call it quantum, the ghost square should actually block.
