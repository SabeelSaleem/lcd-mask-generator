# LCD Mask Generator

A desktop program for making photolithography masks that are shown on a liquid crystal display (LCD). Instead of ordering a new photomask for every design, a new pattern is a new image file.

It was made for the projection lithography system in [Rapid-Prototyping Nanofabrication](https://doi.org/10.15760/honors.1913), a 2026 senior capstone project by a team of five at Portland State University.

![The mask generator with a zone plate pattern](images/mask-generator.png)

## How It Works

The panel is a monochrome LCD with 8520 columns and 4320 rows, but it is driven like a color screen that is only 2840 pixels wide. The red, green and blue value of each pixel controls three separate columns.

A normal image would treat those three columns as one and lose two thirds of the horizontal detail. This program works at the full 8520 columns and packs every three of them into one color pixel when it saves. That is why a saved mask shows colored edges on a normal screen.

| Panel Columns | Color Value |
|---|---|
| 0, 3, 6 and so on | Red |
| 1, 4, 7 and so on | Green |
| 2, 5, 8 and so on | Blue |

## What It Does

- **Tile:** draw one tile and repeat it across the panel. The brush wraps around the edges, so the repeats join without a seam.
- **Full Canvas:** draw directly on the full panel.
- **Image Import:** turn any picture into a black and white mask, with live controls for size, position, threshold and dithering.
- **Test Patterns:** single columns, solid colors and a resolution chart for checking that the panel is wired as expected.
- **Projects:** save and reopen all three drawings, with undo and redo.

![Importing an image with live placement and threshold controls](images/image-import.png)

## Run It

```
pip install -r requirements.txt
python mask_generator.py
```

The `examples` folder has a zone plate picture, the mask made from it and the resolution chart. For a different panel, change the panel size and `SUBPIXEL_ORDER` near the top of `mask_generator.py`.

## Future Work

- **Lens distortion correction:** bend the mask the opposite way, so the pattern comes out straight after passing through the optics.
- **Correction for the printed result:** compare the pattern in the photoresist with the design and adjust the mask to match. One example is widening lines that print too thin. The chip industry calls this optical proximity correction.

## Use of AI

The code in this repository was written mostly with Claude, an artificial intelligence (AI) assistant. The engineering around it, on the real display and optics, is by Sabeel Saleem Mohammed and the capstone team.

## License

MIT License.
