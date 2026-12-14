# YOLOVAL · Game detection models in ONNX

**Latest update · December 2026 (1203)**

I publish game-specific ONNX models for analyzing gameplay footage. This December update includes a [searchable table of all 190 model specifications](onnx-specs-1203.csv) and 32 visual examples. You can check the input size, output shape and class names before choosing a file.

**[Browse the GameVision catalog at yoloval.cc.cd](https://yoloval.cc.cd/?utm_source=github&utm_medium=showcase&utm_campaign=december_1203)** · **[View prices and downloads on Patreon](https://www.patreon.com/c/sugaraigogo/shop)**

The reference table and gallery are free to browse. I sell the ONNX files independently on Patreon. For a single model, select your game, export version and input size in the catalog. **View on Patreon** opens the matching listing.

## How to read the specifications

Two models can take the same input size and return different outputs. Here are three entries from the December catalog.

| Game | Export | Input size | Output shape | Classes |
| --- | --- | --- | --- | --- |
| Apex Legends | v11 | 416 × 416 | [1, 7, 3549] | 3 |
| Apex Legends | v26 | 416 × 416 | [1, 300, 6] | 3 |
| Delta Force | v11 | 416 × 416 | [1, 11, 3549] | 7 |

1. Find your game or variant in the [CSV](onnx-specs-1203.csv). The 38 game and export combinations each come in five square input sizes, from 192 to 640 pixels.
2. Match the exact size your software expects. The options are 192, 256, 320, 416 and 640.
3. Compare the output shape and class order. The first name in the class list is class ID 0. The December Delta Force exports list seven classes. VALORANT red, yellow and purple outlines have separate entries.

## Detection gallery

[![32 gameplay detection examples in four panels, including CS2, VALORANT, Apex Legends, PUBG, Delta Force and Arena Breakout](gamevision-gallery.jpg)](gamevision-gallery.jpg)

The gallery also includes CrossFire, Call of Duty (COD23), Strinova, Overwatch, Game for Peace, SKJH and THE FINALS. The original screenshots are shared across versions. Use the table for current filenames and specifications. These examples illustrate individual scenes, and performance varies with footage and software.

[Archived full-resolution gallery with earlier 1026 filenames](yoloval.cc.cd_Detection_Overview_32_ONNX_EN.png)

YOLOVAL is an independent publisher. Game names identify the footage shown. No endorsement by the game publishers or third-party software developers is implied.
