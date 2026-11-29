# Palace V2

This is the single-player desktop edition of Palace. One person plays against as many as three computer opponents, all on the same machine. The first decision comes before anyone takes a turn. Out of six cards in hand, which three are worth saving face up for the end of the game?

An opponent's exposed cards give you some information now about a turn that might be many draws away. You can keep a pair together, save a ten to clear a difficult pile, or get stuck picking the whole pile up. The game handles the deal, computer decisions, draw pile, and final blind plays locally.

![Palace table after the opening selection, with a player's hand and table cards arranged opposite a CPU opponent](docs/screenshots/table.png)

*A two-player game against the CPU, just after the opening cards have been confirmed.*

## A hand against the computer

On **Play**, choose a player count and difficulty. Outline three cards and press **Confirm** to put them on the table. On later turns, select a playable card and press **Place**. Generally you must match or beat the pile. A two resets the rank, a seven sets an upper limit of seven for ordinary cards on the next play, and a ten clears the pile. A player who cannot play picks up the pile.

![Three of the six opening cards outlined in blue above an enabled Confirm button](docs/screenshots/opening-hand.png)

*You can change your three selections before clicking Confirm.*

After the draw deck runs out, players work through their remaining hand, their three face-up cards, then their face-down cards. The first out wins. The **Rules** screen explains the special cards. **Online** opens a lobby menu whose Host and Join buttons have no connection handlers.

## Choosing a three-player deal

![The actual setup dialog with Player vs. CPU vs. CPU and Medium selected](docs/screenshots/three-player-setup.png)

*This combination gives one human and two computer seats. The match starts when you press OK.*

The choice of table size changes how long you can rely on drawing replacements. At the table pictured in the setup dialog, 27 cards leave the deck at the deal and 25 remain. With one computer opponent the corresponding stock is 34. The six cards you see are all candidates for the face-up row. Putting three there leaves the other three available from your first turn. The three already face down remain a surprise even to you.

Suppose your hand later holds two nines and a ten over an eight. Putting down both nines spends the pair and draws up to two replacements. Playing the ten clears the pile and lets you lead again, but spends a card that could have cleared a harder pile later. Near the end, check the deck count before making the same choice. Once the stock is empty the pair leaves your hand two cards smaller. Only after that hand empties do the cards you set aside in the opening become available. [Selection dialog](HomeScreen.py) · [Turn and draw logic](Controller.py)

## Reading the table

A two-player deal uses nine cards per person and leaves 34 in the draw deck. The three bottom cards remain hidden while you choose which three of the other six to expose. The cards left in your hand are the ones you can play immediately. Clicking a selection again lets you change your mind before confirming it.

On a normal turn you can select several cards of the same rank. Say the pile shows an eight and you have two nines. Playing both removes two cards from your hand, and the game draws replacements until you have three in hand or the deck runs out. Four consecutive cards of the same rank on the pile clear it, even if different players contributed them. Picking up adds the pile to your hand, so you may have many more than three cards to shed.

The endgame changes what information you have. Face-up table cards become available once your hand and the draw deck are empty. After those, you choose among the three blind cards. A revealed card that cannot legally go on the pile makes you take it up. The computer's face-down plays use the same uncertainty. [Turn and endgame rules](Controller.py) · [Player card collections](Player.py)

## How the computer plays

The Python controller manages the pile and turn order. A separate AI player picks the computer's moves. On Easy, it looks for the lowest playable ordinary card before spending a two or ten. **Hard** and **Impossible** call the same strategy in V2. PySide6 supplies the Qt windows and clickable card controls. The cards use local artwork, and `pyqtdarktheme` supplies the Qt theme. [Controller](Controller.py) · [AI player](AIPlayer.py) · [Card artwork](_internal/palaceData/cards)

On Medium, the AI distinguishes ordinary cards from twos and tens, prefers a playable seven on a nonempty pile, and can place matching low cards together. Those decisions explain why an opponent might play two cards on one turn and leave a higher single card in hand. The difficulty setting changes the move selector, while the controller still runs the deal, validates human plays, and advances the table. [Difficulty selection](HomeScreen.py)

## Run locally

In a Windows Python 3.11 environment, install `PySide6==6.7.3` and `pyqtdarktheme==2.1.0`, then run `python main.py` from the repository root. [Windows environment commands](https://github.com/mikelit15/PalaceAppV2/blob/cca5da2208a26c0c2ce31e6304308d1792e1af45/README.md#start-the-game)
