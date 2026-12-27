# Stop the Clock

The phone page for a house party mystery game. Each printed QR code opens this page, shows a sealed envelope, and reveals one clue when tapped.

Live page: https://owenthegrey.github.io/stop-the-clock/

## How it works

- The whole site is one file, `index.html`. There is no build step.
- Every QR code links to the same page with a code word on the end, such as `#raven`.
- The code words and clue text are in the `clues` list near the bottom of `index.html`.
- A missing or wrong code word shows a "Dead end" page.

## Making changes

- To fix a clue, edit its text in `clues` and commit to `main`. The site updates in a minute or two.
- Do not change a code word, the repo name or the file name after the QR cards are printed. The printed codes would stop working.
- This repo is public, so keep the answer to the mystery and any personal details out of it.
