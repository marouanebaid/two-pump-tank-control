# Cause and effect

Read a row like a sentence: if this cause happens, do every X on its line.

| # | Cause | Start lead pump | Start lag pump | Stop P-101A | Stop P-101B | Close XV-101 | Horn | Stays until Reset |
|---|---|---|---|---|---|---|---|---|
| 1 | PB_Stop pressed (Manual) |  |  | X |  |  |  |  |
| 2 | LSH_101 high (Auto) | X |  |  |  |  |  |  |
| 3 | LSL_101 low (Auto) |  |  | X | X |  |  |  |
| 4 | LSHH_101 high-high for 2 s |  | X |  |  | X | X |  |
| 5 | Level high alarm, 80 % |  |  |  |  |  | X |  |
| 6 | Level high-high alarm, 90 % |  | X |  |  | X | X |  |
| 7 | LT_101 bad signal, below 3.8 mA |  |  |  |  |  | X |  |
| 8 | P-101A fail to start, 5 s |  |  | X |  |  | X | X |
| 9 | P-101B fail to start, 5 s |  |  |  | X |  | X | X |
| 10 | Sequence step timeout, 60 s |  |  | X | X | X | X | X |
