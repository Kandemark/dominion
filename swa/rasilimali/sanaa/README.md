# Artwork

Dominion draws everything in code, but it will show real artwork when the
files below are present. The game reads PNG itself (`moduli/onyesho/png.swa`):
8-bit RGB or RGBA, palette or greyscale, not interlaced.

| File | Used for | Size |
| --- | --- | --- |
| `kupakia.png` | Loading screen background, behind the parliament and progress bar (already darkened toward the bottom) | 1920 x 1080 or larger, 16:9 |
| `utangulizi/gari.png`, `jukwaa.png`, `kuba.png` | Intro: the KAJARA opening and the three ages | 1920 x 1080 RGB |
| `utangulizi/tiflis.png`, `askari.png`, `nevsky.png` | Intro: the 1917 photographs (public domain) and the title | 1920 x 1080 greyscale |
| `utangulizi/k_shina.png`, `k_juu.png`, `k_chini.png`, `k_jina.png` | The K in pieces (stem, upper arm, lower arm) and the KAJARA name, on one canvas | white with alpha, K height 400 |
| `utangulizi/d.png` | The D of DOMINION | white with alpha |

Images fill the screen without stretching (edges are cropped on other aspect
ratios). The marks are white and are drawn in the game's own white; never
tint them. If any intro file is missing the intro is skipped and the game goes
straight to the first page. All of these files are made by
`sanaa_ya_mchezo.py` in the Dominion mockups folder.

When `kupakia.png` is missing, the game draws its own revolution scene
(crowd, flags, domed parliament) in `moduli/skrini/mandhari.swa`.
