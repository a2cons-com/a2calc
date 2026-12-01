<!-- The next build's "What to Test", in plain words. First line: one
     sentence summing up the build (it opens the TestFlight email). Then what
     changed and what to check. scripts/testflight.sh sends it, archives it
     to docs/testflight-history.md and resets this file. -->

Hiding or unpinning the drawing no longer covers the results card.

What changed

- With the drawing hidden, or Small or Large not pinned, the drawing and its Hide / Small / Large bar sat lower than they should and covered the top of the results card, with an empty strip above. They now sit right under the buttons at the top.

What to check

- In Stairs and a couple of other takeoffs: Hide, then Small and Large with Pin off, then scroll. Nothing should overlap the results card and there should be no empty strip.
