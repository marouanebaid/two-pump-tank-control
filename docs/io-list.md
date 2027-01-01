# I/O list

| Tag | Type | Description | Signal |
|---|---|---|---|
| PB_Start | DI | Start push button | 1 = pressed |
| PB_Stop | DI | Stop push button, wired closed | 1 = healthy, 0 = pressed |
| HS_Auto | DI | Auto / Manual selector | 1 = Auto |
| PB_Reset | DI | Fault reset push button | 1 = pressed |
| LSL_101 | DI | T-101 low level switch | 1 = level above low |
| LSH_101 | DI | T-101 high level switch | 1 = high reached |
| LSHH_101 | DI | T-101 high-high level switch | 1 = high-high reached |
| P101A_RunFB | DI | P-101A running feedback | 1 = running |
| P101B_RunFB | DI | P-101B running feedback | 1 = running |
| LT_101 | AI | T-101 level transmitter | 4 to 20 mA = 0 to 100 % |
| P101A_Run | DO | P-101A run command | 1 = run |
| P101B_Run | DO | P-101B run command | 1 = run |
| XV_101 | DO | Inlet valve command | 1 = open |
| Horn | DO | Alarm horn | 1 = sounding |

10 inputs, 4 outputs. Alarms, faults, timers and counters live inside the PLC.
