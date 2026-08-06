# Swipe or Broke

A browser-based financial-literacy game about spotting money traps, scams, and smart moves before time runs out. Swipe left for **NAH** when a card is a trap; swipe right for **BET** when it is a good financial move.

## Play

No install or build step required. Open `index.html` in a modern browser.

## Controls

- **Swipe or drag left**: reject a trap
- **Swipe or drag right**: take a good move
- **Left / Right arrows**: play with a keyboard
- **NAH / BET buttons**: play with taps or clicks
- **Speaker button**: toggle game sound

## How it works

Each run presents timed cards from four categories: scams, money traps, good financial moves, and harder scenarios where the labels are hidden. Correct answers earn cash, build streak multipliers, and can trigger golden-card bonuses. Wrong answers, or letting the timer expire, cost one of three lives.

Clear five escalating leagues to unlock the full game:

1. **Rookie**
2. **Hustler**
3. **Boss**
4. **Shark**
5. **Old Money**

Leagues increase card count, shorten decision time, raise the required passing score, and eventually apply cash penalties for misses. After each run, the game shows accuracy, best streak, earnings, and an explanation for missed cards.

## Technical notes

Swipe or Broke is a dependency-free single-page app. HTML, CSS, and JavaScript live in `index.html`; sound effects use the Web Audio API, so there are no audio assets to download. Browser-local progress, including unlocked leagues, stars, career earnings, best streak, and mute preference, is saved under `sob-prog` and `sob-muted`. No data is sent to a server. The game also respects the browser's reduced-motion preference.
