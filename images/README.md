# Images

| File           | Shows                                              | Source         |
|:---------------|:---------------------------------------------------|:---------------|
| `demo.gif` | a first session, from `M-x org-noter` to a page note | screen capture |
| `parent-prompt.png` | the prompt for the parent note | one frame of the same capture |
| `session.png` | the PDF beside its new note | one frame of the same capture |
| `workflow.png` | what happens when `M-x org-noter` runs in a PDF buffer | `workflow.dot` |

## License

Copyright (C) 2026 Blaine Mooers.

The files in this folder are licensed under the Creative Commons Attribution
4.0 International License (CC BY 4.0). The file [LICENSE](LICENSE) holds the
text of the license. The code of autoslip-noter stays under the GNU General
Public License, as stated in the `LICENSE` file at the root of the repository.

A suitable credit line is "Image from autoslip-noter by Blaine Mooers,
CC BY 4.0, https://github.com/MooersLab/autoslip-noter".

## Remaking the recording

Remake the recording when a prompt changes. It was made on 2026-12-19 with
GNU Emacs 32.0.50 on macOS as follows.

1. Emacs was started with `emacs -Q` in a frame of about 1000 by 640 pixels,
   with the `modus-operandi` theme, JetBrains Mono at height 150, and
   `fido-vertical-mode`. The bars were turned off.
2. The org-roam directory held five made-up notes, one of them without a
   folgezettel address. The PDF is a sample that was written for the
   recording, and it was shown with doc-view.
3. The window was captured with `screencapture -l` after each step.
4. The frames were joined with ImageMagick at a width of 900 pixels and a
   palette of 64 colors.

## Redrawing the workflow diagram

Edit `workflow.dot` when a step of the workflow changes. Then run the
following command from the repository root. This step needs Graphviz.

```bash
dot -Tpng -Gdpi=110 images/workflow.dot -o images/workflow.png
```
