# publica-rabbit

An [Evil Rabbit](https://www.evilrabbit.com/)-style particle landing page,
built around the Publica.la logo.

Live demo: https://<your-username>.github.io/publica-rabbit/

## How it works

The page rasterises the Publica.la logo onto an off-screen canvas, samples
every Nth opaque pixel into a particle, then animates ~10–20k particles every
frame with a spring force pulling them home and a soft-falloff cursor
repulsion pushing them away. The canvas is cleared with a semi-transparent
black each frame to get the smoky / ringed trail look.

All tuning lives at the top of `index.html`:
`STRIDE`, `REPEL_RADIUS`, `REPEL_STRENGTH`, `SPRING`, `DAMPING`, `TRAIL_ALPHA`.

Single self-contained HTML file. No build, no dependencies.
