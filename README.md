# Flock and Awe: levels

This repo is public on purpose. It holds only `stages.json`, the list of places
the game downloads when it starts. The game itself is in a separate private repo.

Live file: https://christclad.github.io/flock-and-awe-levels/stages.json

**Don't edit this file directly.** Edit `levels/stages.json` in the game repo,
test it there, then run `./publish_levels.sh` from the game repo. That script
checks the file with the game's own rules before copying it here and pushing.

Rules the game relies on:
- Raise `"version"` every time you publish, or players won't pick up the change.
- Only add new stages to the **end**. Never reorder or remove them: saved
  progress counts stages in order.
- A stage that uses something added in a newer app gets `"min_app": <n>`.
