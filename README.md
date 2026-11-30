# Cutest Cat Picture Showdown

[![make.fun](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/Djebrix/cutest-cat-picture/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/Djebrix/cutest-cat-picture/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

Entry for the [Cutest Cat Picture Showdown](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429) bounty on make.fun.

## The picture

Miso, a chubby orange tabby kitten, peeking out of a cardboard box with
her little paws draped over the edge, a "MISO" name tag on the box, a yarn
ball beside it, and one small heart floating above her head.

## How it is made

`main.py` draws the picture with the Python standard library only — a
tiny scanline rasteriser (circles, ellipses, polygons, thick lines, arcs)
rendered at 2x and downsampled for smooth edges, then encoded as a PNG
by hand (`zlib` + `struct`). No third-party packages, no network, no
files read: the grading sandbox is a bare `python:3.13-slim` image, so
Pillow is not available there.

## Run

```sh
python3 main.py   # writes /output/entry.png (1024x1024, ~23 KB)
```

Two runs are byte-identical: no randomness, no clock, no environment
input, fixed zlib settings. Runs in about 2 seconds.
