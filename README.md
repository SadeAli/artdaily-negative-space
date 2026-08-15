# Negative Space — an Art Daily drill

Trace the trapped paper, not the objects. Each round builds three
compositions (a mug and its handle hole, a pierced arch, interlocking
arcs, leaning slabs) around one enclosed gap. The gap breathes twice
in a blue wash, goes silent, and you draw its outline right on top of
the picture — three spaces per round, slimmer each time.

The gap polygon is generated *first* and the silhouettes are built
around it, so the ground truth is exact. Scoring is a symmetric
chamfer between your strokes and the dense-sampled true boundary,
normalized by the gap's bounding diagonal: distance is measured
point→path (not point→sample), so a fast, sparsely-sampled drag is
not punished for your device's event rate, and the two directions
are combined by the *worse* one, so being close and being complete
both have to hold (pure functions at the top of `js/game.js`).
Plain HTML/CSS/JS, no build, no
trackers; protocol via the vendored, unmodified `js/artdaily-sdk.js`
— see the artdaily repo's `GAME_GUIDE.md`.

Play it live: https://sadeali.github.io/artdaily-negative-space/
