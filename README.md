# Declaration Whist

A single-page score tracker for 4-player Declaration Whist. Open `index.html` in any browser (works offline; games are saved in the browser, and to the cloud when opened as a claude.ai artifact).

- A game is 26 hands: 13 cards each down to 1, then back up from 1 to 13.
- Set player names (clockwise), first dealer, exact-bid bonus, and whether the dealer is barred from making total bids equal the number of tricks.
- Each hand: the deal passes left and trumps rotate (♥ ♣ ♦ ♠, then no trumps). Enter declarations (dealer bids last), then tricks won.
- Scoring: 1 point per trick, plus the bonus for winning exactly the number declared.
