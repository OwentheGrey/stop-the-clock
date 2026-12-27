# Stop the Clock

The phone page for a house party mystery game. Each printed QR code opens this page, shows a sealed envelope, and reveals one clue.

Live page: https://owenthegrey.github.io/stop-the-clock/

## How it works

- The whole site is one file, `index.html`. There is no build step.
- Every QR code links to the same page with a code word on the end, such as `#raven`.
- **Evidence A to H** open with a tap. Their text is in the `clues` list near the bottom of `index.html`.
- **Case 1 to 6** are for game winners. They stay locked until the player types the 3-digit number from their prompt card. Their text is scrambled in the `cases` list.
- A missing or wrong code word shows a "Dead end" page.

## Making changes

- To fix an Evidence clue, edit its text in `clues` and commit to `main`. The site updates in a few minutes.
- To change a Case clue, scramble the new text again: `btoa(mix(codeWord, number, 'ok|' + text))`, using the `mix` function in `index.html`. Use plain keyboard characters only. The number is not stored here, so get it from the printed prompt card.
- Do not change a code word, the repo name or the file name after the QR cards are printed. The printed codes would stop working.
- This repo is public, so keep the answer to the mystery, the secret numbers and any personal details out of it. The scrambling only stops a casual look.
