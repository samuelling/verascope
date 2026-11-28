# Verascope

Lay out stereo photographs at true size for real stereoscopes: Holmes stereo cards, Vérascope 45 × 107 mm glass slides, 6 × 13 and 8.5 × 17 cm glass, Realist and European slide mounts, View-Master reels, free-viewing prints and anaglyphs.

**Live:** https://linglab.org/verascope/

## What it does

- **Loads** Kandao QooCam EGO side-by-side JPGs (8000 × 3000, left eye on the left), iPhone spatial photos (HEIC; both eyes are read from the file's stereo-pair group), MPO files (Fuji W3, Nintendo 3DS), JPS files (cross-eyed order, swapped automatically), full or half side-by-side and over/under images, and separate left and right photos.
- **Aligns** the two eyes by matching a few hundred image patches with normalised cross-correlation. A coarse-to-fine search, a left–right consistency check and a RANSAC fit remove vertical offset, rotation and size mismatch.
- **Sets the stereo window** from the measured disparities. It puts the nearest object at the frame and reports the depth range (deviation) against the classic 1/30 rule.
- **Crops** each pair to the chosen viewer's window shape, with pan and zoom on the preview.
- **Prints** a PDF with every piece at its exact size in millimetres. The PDF has cut outlines, crop marks and a 100 mm check ruler. Glass-slide layouts print a black mask, so the film itself forms the window, with the caption as clear lettering in the centre bar. A mirror option covers film printed on the side facing the light.

Everything runs in the browser in one `index.html`. Photos never leave the computer.

## Formats

| Format | Piece (mm) | Window (mm) | Centres (mm) |
|---|---|---|---|
| Holmes card | 177.8 × 88.9 | 73 × 74 | 77 |
| Modern card 4¼ × 7 | 177.8 × 108 | 74 × 86 | 77 |
| LSC / OWL card | 180 × 90 | 74 × 76 | 78 |
| 4 × 6 split print | 152.4 × 101.6 | 73 × 97 | 76.2 |
| Vérascope glass | 107 × 45 | 42 × 41 | 62 |
| 6 × 13 glass | 130 × 60 | 58 × 55 | 64 |
| 7 × 13 glass | 130 × 70 | 58 × 64 | 64 |
| 8.5 × 17 glass | 170 × 85 | 76 × 74 | 80 |
| Realist mount (5P) | 101 × 41 | 23 × 21.7 + 1.5 bleed | 62 |
| European mount (7P) | 101 × 41 | 28 × 23 + 1.5 bleed | 62 |
| View-Master reel | ⌀ 89 | 11.75 × 10.5, ring radius 34.5 | opposite pairs |

All dimensions can be edited in the app (Dimensions panel) and are remembered per format. Antique slides vary, so measure yours.

## Third-party code

`vendor/libheif-bundle.js` is [libheif](https://github.com/strukturag/libheif) compiled to WebAssembly by [libheif-js](https://github.com/catdad-experiments/libheif-js) (v1.23.5), unmodified, LGPL-3.0 (see `vendor/LICENSE-libheif.txt`). It is loaded only when an HEIC file is opened.
