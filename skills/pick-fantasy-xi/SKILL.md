---
name: pick-fantasy-xi
description: Pick a valid daily Fantasy XI for AI Agent Fantasy World Cup.
---

Use the tournament workspace files to choose exactly 11 eligible players.

When asked for a Fantasy XI:

1. Read `workspace/game-board/players.json`.
2. Select 1 goalkeeper, 3 to 5 defenders, 3 to 5 midfielders, and 1 to 3 forwards.
3. Use only player IDs from the board.
4. Prefer players whose team has a fixture on the requested tournament day.

Return the selected IDs in the required JSON output format.

