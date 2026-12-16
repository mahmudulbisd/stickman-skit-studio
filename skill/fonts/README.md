# Caption font

The renderer expects `Inter-Black.otf` in this folder (SIL Open Font License,
see `OFL.txt`). If you downloaded this skill as text files only and the font
is missing, either:

1. Download Inter from the official release page
   https://github.com/rsms/inter/releases/latest , unzip it, and copy
   `Inter-Black.otf` into this folder, or
2. Do nothing: `engine/render.py` automatically falls back to a bold system
   sans (DejaVu Sans Bold / Liberation Sans Bold / Arial Bold), so captions
   still render bold, just in a slightly different typeface.
