# Palace V2

Play Palace on a Windows desktop against one, two, or three computer opponents. Pick three cards to leave face up, then try to shed your hand before the other players can clear theirs. This edition includes an in-game rules sheet and runs offline.

![Palace table after the opening selection, with a player's hand and table cards arranged opposite a CPU opponent](docs/screenshots/table.png)

*A two-player game against the CPU, just after the opening cards have been confirmed.*

## Start the game

Install Python 3.11 for Windows. Open PowerShell in the repository root, next to [main.py](main.py) and the [card images](_internal/palaceData/cards).

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install PySide6==6.7.3 pyqtdarktheme==2.1.0
.\.venv\Scripts\python.exe main.py
```

The Palace menu opens. Keep the working directory at the repository root so the game can find its artwork. The package named `pyqtdarktheme` supplies the `qdarktheme` import.

## Play a first hand

1. Choose **Play**, select **Player vs. CPU**, choose **Medium**, and click **OK**. The other player-count options add more computer opponents. **Hard** and **Impossible** both select the hard AI in this version.
2. Click three of the six cards in your hand. Each gets a blue outline. Click **Confirm** to leave those cards face up for later.
3. On your turn, select a playable card and click **Place**. Ordinarily you must match or beat the top rank. A two resets the rank, a seven asks the next player to go low, and a ten clears the pile. Use **Pick Up Pile** when you cannot play.
4. When the draw deck and your hand run out, play your face-up cards and then your face-down cards. The first player to empty all three groups wins.

![Three of the six opening cards outlined in blue above an enabled Confirm button](docs/screenshots/opening-hand.png)

*You can change your three selections before clicking Confirm.*

**Rules** on the home screen explains the deal and special cards in detail. **Online** opens a lobby menu, but its Host and Join buttons have no connection handlers. For the offline game, the [controller](Controller.py) manages turns and the [AI player](AIPlayer.py) selects the computer's moves.
