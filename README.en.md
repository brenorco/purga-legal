# PurgaLEGaL

[Português](README.md) · **English**

![PurgaLEGaL icon](imagens/icone.png)

In every print with more than one color, the printer cleans the nozzle on a tower that becomes waste. **PurgaLEGaL** prints that tower as **stackable blocks**. Your model and its color changes stay the same.

## What it does
- **Always the same size**: the pieces are made to fit the ones from other prints, on any printer.
- **3D drawing of the pieces** in an OrcaSlicer tab, level by level.
- **Checks first**: the panel tells you what is missing and has a "Fix it for me" button.
- **Decides by itself**: if it is not worth it (thin model, small tower), the normal tower is printed and it tells you why.
- **In English and Portuguese**: it follows the OrcaSlicer language, or you choose it in the tab.
- **Does not use the internet.**

## Example: a 4-color penguin
![The penguin, the prime tower it produces, the separated levels and an armchair built from the same pieces](imagens/exemplo-montagem-en.png)

In this print, the prime tower becomes these 6 pieces:

![1 block 1×4, 2 blocks 2×4, 2 blocks 2×2 and 1 medium block 2×4, with their sizes](imagens/exemplo-pecas-en.png)

- The drawings come from a real slice (Bambu Lab A1, 0.16 mm layers). They are not photos of printed pieces yet.
- The tower made of pieces uses 24.1 g; the normal one would use 22.9 g.
- The block colors in the drawing just tell the pieces apart. In the print they come out mixed.
- The pieces change with the model, the printer and the settings.
- To try it, download the [penguin 3MF](https://github.com/brenorco/purga-legal/raw/main/exemplo/pinguim-4-cores.3mf), an OrcaSlicer project for the Bambu Lab A1 with the 4 colors already set. With other settings or another printer, the tower pieces change.

## How to use it
1. Turn on the prime tower (Process > Multimaterial).
2. Open the **PurgaLEGaL** tab and click **Turn blocks on**.
3. Check where the tower sits on the plate and slice.
4. On Bambu Lab printers the pieces are added when you slice. On other brands, when you export or send.
5. After printing, separate the levels by hand.

## What you need
OrcaSlicer 2.5 or newer, a 0.4 mm nozzle, 2 or more colors of the same filament type, layer height from 0.08 to 0.28 mm and first layer from 0.12 to 0.35 mm.

**Recommended: OrcaSlicer 2.6.0 or newer**, once it is released (it is still in development). The fix that shows the pieces in the preview for every brand has been [proposed to Orca](https://github.com/OrcaSlicer/OrcaSlicer/pull/17513) but not accepted yet. The plugin works on 2.5, just without that preview outside Bambu Lab.

## Good to know
- **Still being tested.** It was sliced with Bambu Lab, Snapmaker, Anycubic, Creality, Flashforge, Prusa, Qidi, Sovol and Voron profiles, but not printed yet. Start with a small model.
- In OrcaSlicer 2.5.5 and earlier, the preview only shows the pieces on Bambu Lab printers. On others, use "See the blocks before exporting".
- The colors come out mixed, and the fit varies with the printer and the filament.
- Do not use it together with the OrcaBricks plugin: keep only one on.

## Access and license
- It reads the file you just sliced and replaces only the prime tower. It keeps its settings in the folder Orca reserves for the plugin. It does not use the internet, talk to the printer or collect data.
- MIT license: you can use, copy and modify it, keeping the copyright notices.
- Questions or problems, including security ones: tell us on [GitHub](https://github.com/brenorco/purga-legal/issues) or Instagram.

## Author and credits
Created by **Breno Corrêa**. Instagram: [@reisda3d](https://www.instagram.com/reisda3d). Code: [github.com/brenorco/purga-legal](https://github.com/brenorco/purga-legal).

- **Made for PurgaLEGaL:** the standard piece size, the checks before and after slicing, the decision on when it is worth it, the tab, the panel, the 3D drawing, the help and the languages.
- **Reused from [OrcaBricks](https://github.com/Xalies/OrcaBricks):** only the part that splits the tower into blocks in the print file, by Sonny Gilbert "Xalies" (MIT license), adapted to always keep the same size.

Independent project, not affiliated with OrcaBricks, OrcaSlicer or any toy brand.

![PurgaLEGaL tab with the drawing of the pieces](imagens/tela-en.png)

## Install
From the [OrcaSlicer plugin store](https://cloud.orcaslicer.com/p/55002d7326a2) (File > Plugins), which tells you when there is a new version. Or download `purga_legal_any.py` and use File > Plugins > install local plugin.

## License
MIT. The full text, with the license of the part that comes from OrcaBricks, is in [LICENSE](LICENSE).
