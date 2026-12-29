# Baby guessing game

A no-build, mobile-friendly baby pool for friends and family. The site is hosted at:

**https://nevarezomar.github.io/baby-guessing-game/**

## How to play

1. Share the site link with family and friends so they can submit their predictions.
2. Each guest copies their **guess link** and sends it to the host.
3. The host opens **Host controls** and imports each guess link. The host can also share a board link to transfer the current board to another browser.
4. After the baby arrives, the host enters the actual details to score the guesses and crown the winner.

The game is static: guesses and results are saved in the browser's local storage, not in a shared online database. Guests' guesses must be imported by the host. Shared links contain the encoded guess or board data, so share them only with people you trust. Anyone with the public site URL can visit the page.

## Hosting

GitHub Actions deploys the contents of the repository to GitHub Pages whenever a commit is pushed to `main` (or when the workflow is run manually). The site URL above becomes available after the first deployment completes.
