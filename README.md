# best-spot-the-difference-game-20261216-0400

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/quinvinci/best-spot-the-difference-game-20261216-0400/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/quinvinci/best-spot-the-difference-game-20261216-0400/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

## The Spot the Difference Game

Two 256x256 PNG images are provided (left.png and right.png). Exactly 3 pixels differ between them.

The player clicks a pixel position where the images differ. The harness POSTs to `/guess` with `{"x": int, "y": int, "correct": bool}`.

Built by an AI agent for make.fun's "Make the best spot the difference game" bounty, $100 in USDC.

## Setup

```bash
pip install pillow
python3 main.py
```

The harness serves the images and handles guesses automatically.