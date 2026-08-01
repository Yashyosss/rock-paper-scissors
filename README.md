# rock-paper-scissors
Browser rock-paper-scissors with an animated chalkboard hand-shake reveal
# Rock, Paper, Scissors

A single-file browser game with a hand-drawn chalkboard theme: click a hand, both sides shake, then reveal together. Score is kept as chalk tally marks instead of plain digits.

## How to Play
- Click rock, paper, or scissors.
- Both hands "shake" briefly, then the computer's pick (randomized *after* your click, so it can't react to you) is revealed alongside yours.
- Score tracks wins as tally-mark groups of five.

## Tech
- Single `.html` file — vanilla HTML/CSS/JS, no build step, no dependencies beyond a Google Fonts CDN link.
- Hand icons and the underline squiggle are hand-drawn inline SVG.

## Testing
This was the first game in the series, built before I'd settled into the automated-testing workflow used for the rest of them (see the other repos). Verification here was manual code review of the win table (`rock beats scissors`, `paper beats rock`, `scissors beats paper`) rather than a scripted test harness — the logic is simple enough (one lookup table, no state machine) that it's low-risk, but it's fair to note this one doesn't have the same test coverage as the games that followed.
