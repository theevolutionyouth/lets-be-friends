# Let's be friends — snakes + ladders

A small web app for the "Let's be friends" campaign. Each player types their name to open their own board, flips a real coin and taps **Heads (+2)** or **Tails (+1)** to move the avatar across a 25-square snakes and ladders board, and on every square they land on can add a group pic plus the names and contacts of the people they met. At the end it builds a recap image of the board and every photo.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and script |
| `apple-touch-icon.png`, `icon-512.png`, `manifest.webmanifest` | The home-screen icon (the avatar on the board's four colours) and app name |
| `board.jpg` | The board art (squares 1–25 with the snakes and ladders, made in Canva) |
| `avatar.png` | The avatar that moves on the board |

## Where it runs

The live version runs as a Claude artifact, which provides shared saving: every player's board, photos and contacts are stored online and seen from any device.

Opened anywhere else (for example straight from this repo or another web host), the app still works, but each device saves its own boards and photos in the browser, with no shared player list.

## Questions and challenges

Heads moves 2 and shows a question; tails moves 1 and shows a challenge. Each square a player can stop on gets its own question and challenge, cycling through the lists; squares at a snake's head or a ladder's foot are skipped because nobody stays there. Square 25 always shows a challenge (it can only be reached with heads), and reaching it ends the game. Tapped the wrong coin? **Oops, undo last move** takes back the last move, including any ladder or snake, and can be tapped again to keep stepping back, all the way to square 1. Journal memories are kept. Reaching 25 sets off a confetti celebration. The recap image shows every square's photo with the names and contacts of the friends met there. **Restart my board** in Settings saves the current board (finished or not) to Finished boards and starts the player again on square 1 with an empty journal. When a board reaches 25 its recap is also saved automatically to the **Finished boards** tab, where anyone can open, save or delete it. The house button goes back to the name screen and the gear button opens Settings. The app's About tab explains the campaign.

## Board rules

- Ladders: 3 → 9, 11 → 18, 15 → 22
- Snakes: 24 → 16, 13 → 7, 8 → 2

These match the board art and are set in `index.html` (`DEFS`). To change them, edit `DEFS` and update the picture in `board.jpg` to match.

In Settings, each player can edit their own heads questions and tails challenges, one per line. The changes apply only to that player's board; **Use the original lists** goes back to the defaults in `DEFS`.
