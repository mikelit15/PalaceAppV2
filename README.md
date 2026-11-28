# Palace V2

This is the single-player desktop edition of Palace. One person plays against as many as three computer opponents, all on the same machine. The first decision comes before anyone takes a turn. Out of six cards in hand, which three are worth saving face up for the end of the game?

![Palace table after the opening selection, with a player's hand and table cards arranged opposite a CPU opponent](docs/screenshots/table.png)

*A two-player game against the CPU, just after the opening cards have been confirmed.*

## A hand against the computer

On **Play**, choose a player count and difficulty. Outline three cards and press **Confirm** to put them on the table. On later turns, select a playable card and press **Place**. Generally you must match or beat the pile. A two resets the rank, a seven sets an upper limit of seven for ordinary cards on the next play, and a ten clears the pile. A player who cannot play picks up the pile.

![Three of the six opening cards outlined in blue above an enabled Confirm button](docs/screenshots/opening-hand.png)

*You can change your three selections before clicking Confirm.*

After the draw deck runs out, players work through their remaining hand, their three face-up cards, then their face-down cards. The first out wins. The **Rules** screen explains the special cards. **Online** opens a lobby menu whose Host and Join buttons have no connection handlers.

## How the computer plays

The Python controller manages the pile and turn order. A separate AI player picks the computer's moves. On Easy, it looks for the lowest playable ordinary card before spending a two or ten. **Hard** and **Impossible** call the same strategy in V2. PySide6 supplies the Qt windows and clickable card controls. The cards use local artwork, and `pyqtdarktheme` supplies the Qt theme. [Controller](Controller.py) · [AI player](AIPlayer.py) · [Card artwork](_internal/palaceData/cards)

## Run locally

In a Windows Python 3.11 environment, install `PySide6==6.7.3` and `pyqtdarktheme==2.1.0`, then run `python main.py` from the repository root. [Windows environment commands](https://github.com/mikelit15/PalaceAppV2/blob/cca5da2208a26c0c2ce31e6304308d1792e1af45/README.md#start-the-game)
