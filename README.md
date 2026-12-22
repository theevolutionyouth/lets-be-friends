# Let's be friends — snakes + ladders

A small web app for the "Let's be friends" campaign. Each player types their name to open their own board, flips a real coin and taps **Heads (+2)** or **Tails (+1)** to move the avatar across a 25-square snakes and ladders board, and on every square they land on can add a group pic plus the names and contacts of the people they met. At the end it builds a recap image of the board and every photo.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and script |
| `board.jpg` | The board art (squares 1–25 with snakes and ladders) |
| `avatar.png` | The avatar that moves on the board |

## Where it runs

The live version runs as a Claude artifact, which provides shared saving: every player's board, photos and contacts are stored online and seen from any device, and only the owner can change the snakes and ladders.

Opened anywhere else (for example straight from this repo or another web host), the app still works, but each device saves its own boards and photos in the browser, with no shared player list.

## Questions and challenges

Heads moves 2 and shows a question; tails moves 1 and shows a challenge. Each square a player can stop on gets its own question and challenge, cycling through the lists; squares at a snake's head or a ladder's foot are skipped because nobody stays there. Reaching 25 ends the game. The app's About tab explains the campaign.

## Board rules

- Ladders: 4 → 6, 10 → 11, 13 → 22
- Snakes: 17 → 15, 12 → 7, 8 → 2

These match the board art and are set in `index.html` (`DEFS`).
