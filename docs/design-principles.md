# Design principles

These rules decide what is in the library and what is left out.

1. **Useful first, then pretty.** Every graphic must answer one question at a glance (am I on target? where is it going? what changed?). If it cannot, it is not included. That is why there is no bare sparkline: it only becomes useful with a value, a label and a change next to it.
2. **Never colour alone.** Status uses shape + text + colour (circle, triangle, diamond), so it survives greyscale, colour blindness and printing.
3. **Number stays next to the graphic.** The picture is for speed, the number for accuracy and screen readers.
4. **Honest scales.** Bars start at zero. Rows of a table share one scale where they are compared (dumbbell). Missing target means an empty cell, not a made-up graphic.
5. **Readable size.** Text inside graphics is at least 10.5 px, key numbers 13 px or more.
6. **Contrast.** Fills and text are at least 3:1 against white (text 4.5:1). The amber is a dark amber (`#B7791F`) for that reason.
7. **One palette.** Green `#16895A`, blue `#2563EB`, amber `#B7791F`, red `#C8372D`, ink `#1B2430`, track `#E3E8EE`. Blue is the neutral "progress" colour; green/amber/red are reserved for status.
8. **Transparent background**, so graphics sit on any table style.
