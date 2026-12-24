# Declaration Whist

A single-page score tracker for Declaration Whist for 2 to 10 players. Open `index.html` in any browser (works offline; games are saved in the browser, and to the cloud when opened as a claude.ai artifact).

- Cards run from the maximum each (13, or 52 ÷ players rounded down) down to 1 and back up.
- Set player names (clockwise), first dealer, exact-bid bonus, and whether the last to declare is barred from making total bids equal the number of tricks.
- Each hand: the deal passes left and trumps rotate (♥ ♣ ♦ ♠, then no trumps). Enter declarations (dealer declares first), then tricks won.
- Scoring: 1 point per trick, plus the bonus for winning exactly the number declared.

## Riddles

`riddles.html` is a separate small page: a random riddle with a hint, the answer, and a button for a new one. Add riddles to the `riddles` list in its script.
