# YOLOVAL · ONNX models for VALORANT, Apex Legends and Counter-Strike 2 (CS2)

YOLOVAL is a collection of ONNX object detection models for **VALORANT**, **Apex Legends** and **Counter-Strike 2 (CS2)** gameplay footage. The December 2026 update (1203) includes [190 model specifications](onnx-specs-1203.csv) and [32 gameplay examples](#gameplay-examples).

## Find your game

| Game | Available exports | What to check |
| --- | --- | --- |
| [VALORANT](https://yoloval.cc.cd/?q=VALORANT&utm_source=github&utm_medium=showcase&utm_campaign=december_1203#catalog) | v8, v11 | Choose the red, yellow or purple outline that matches your footage. |
| [Apex Legends](https://yoloval.cc.cd/?q=Apex%20Legends&utm_source=github&utm_medium=showcase&utm_campaign=december_1203#catalog) | v8, v11, v26 | Check which output shape your software expects. |
| [Counter-Strike 2 (CS2)](https://yoloval.cc.cd/?q=CS2&utm_source=github&utm_medium=showcase&utm_campaign=december_1203#catalog) | v8, v11 | Choose the standard or missed-shot detection variant. |

**[Browse the full GameVision catalog](https://yoloval.cc.cd/?utm_source=github&utm_medium=showcase&utm_campaign=december_1203)** · **[View prices and downloads on Patreon](https://www.patreon.com/c/sugaraigogo/shop)**

The specification table and gallery are free. I sell the ONNX files independently on Patreon. Select a game, export version and input size in the catalog. **View on Patreon** opens the corresponding listing.

## Compare model specifications

These three v11 exports all accept a 416 × 416 image. Their outputs differ.

| Game and variant | Output shape | Classes |
| --- | --- | ---: |
| VALORANT (Yellow) | [1, 6, 3549] | 2 |
| Apex Legends | [1, 7, 3549] | 3 |
| Counter-Strike 2 (CS2) | [1, 8, 3549] | 4 |

The [full CSV](onnx-specs-1203.csv) lists five input sizes for each of the 38 game and export combinations. Choose 192, 256, 320, 416 or 640 pixels to match your software, then check the output shape and class order. The first name in each class list is class ID 0.

## Gameplay examples

[![VALORANT, Apex Legends and Counter-Strike 2 (CS2) detection examples from the 32-image YOLOVAL gallery](gamevision-gallery.jpg)](gamevision-gallery.jpg)

The gallery also covers PUBG: Battlegrounds, Overwatch, Call of Duty (COD23), THE FINALS, CrossFire, Strinova, Game for Peace, SKJH, Delta Force and Arena Breakout. The original screenshots are shared across versions. Refer to the specification table for current filenames and class lists. These images illustrate individual scenes and do not measure accuracy or speed.

[Archived full-resolution gallery with earlier 1026 filenames](yoloval.cc.cd_Detection_Overview_32_ONNX_EN.png)

YOLOVAL is an independent publisher. Game names identify the footage shown. No endorsement by game publishers or third-party software developers is implied.
