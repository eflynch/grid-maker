# Cryptic crossword builder

A local, single-file builder for cryptic crosswords with freeform (non-symmetric) grids. Use it at https://eflynch.github.io/cryptic-crossword/ or open `index.html` locally; nothing to install.

## Using it

- Type answers one per line as `ANSWER | clue`. Leave the clue off for answers you haven't clued yet. Spaces and hyphens in the answer set the enumeration, e.g. `SING ALONG` gives (4,5).
- **Fit grid** auto-places the answers to maximize crossings. Locked answers stay put; everything else is re-fitted. Raise "Fit time" for dense grids.
- Click a square or clue to select an answer (click a square twice to switch across/down). **L** locks/unlocks, **Del** removes, **M** or drag moves it (**R** turns it, **Esc** cancels). Answers moved by hand are locked; anything in the way is bumped and re-placed if possible.
- Click an answer in the "Not placed" list to place it by hand.
- **Print puzzle** prints a blank grid with clues; **Print answer key** prints it filled in.
- **Save file** / **Open file** store the puzzle as JSON. Work in progress is also kept in the browser.

## How the fitter works

Random greedy restarts (place the best answer/spot pair by crossings, length and centrality), then a ruin-and-rebuild search: knock out a few answers or a block of the grid, force in missing answers, refill greedily, and keep the change if it's no worse (with some annealing early on).
