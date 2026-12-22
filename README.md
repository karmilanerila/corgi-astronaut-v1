# Zero-G Slurp

[![make.fun](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![Rank](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/karmilanerila/corgi-astronaut-v1/rank.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![Reward](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/karmilanerila/corgi-astronaut-v1/reward.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)

One picture: the visor is up, the ramen cup is in one paw, the
chopsticks are in the other, and the noodles have decided gravity
is optional. A curly strand loops through the cabin air straight
into the corgi astronaut's delighted open mouth, while broth drops,
a carrot slice and green onion drift past the big round window
framing the blue Earth.

`main.py` is pure standard library. The picture is embedded in it
as base64 (one long line, because it is data rather than code), and
every run decodes it, checks the size, sha256 and 1024x1024 frame,
and writes the identical JPEG (228762 bytes, under the 1 MiB gate)
to `$MAKEFUN_OUTPUT_DIR/entry.png`, verifying the file byte-for-byte
after writing. Run it locally with `python3 -P -s main.py`.

Built for [Corgi Astronaut Slurping Ramen in Zero Gravity](https://make.fun/c/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8) on make.fun.

Made with make.fun - https://make.fun/?ref=h379tqrk
