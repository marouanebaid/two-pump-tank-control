# Two-pump tank control (Studio 5000)

Personal project. One tank, one inlet valve, two export pumps, programmed in ladder for a ControlLogix controller and tested on Studio 5000 Logix Emulate.

![Live ladder, pump A running in Auto](images/ladder-p101a-auto-live.jpg)

**Project page with drawings and screenshots:** https://marouanebaid.com/two-pump-tank/

## What it does

| In | The controller | Out |
|---|---|---|
| 9 switches and buttons, 1 level transmitter | ControlLogix program, 10 routines, 1 reusable motor block | 2 pump commands, 1 inlet valve, 1 horn |

- **Auto pump-down:** the lead pump starts at the high level switch and runs down to the low level switch.
- **Lead and lag:** the lead pump swaps every cycle. High-high level calls the second pump. A faulted pump is replaced by the other one.
- **Fail to start:** no running feedback after 5 s latches a fault, drops the command and sounds the horn until Reset.
- **Analog level:** 4 to 20 mA scaled to percent, high and high-high alarms with hysteresis, bad-signal detection.
- **High-high protection:** closes the inlet valve.
- **Batch sequence:** fill, hold, pump down, with a 60 s timeout on every step.

## How the program is organised

| Routine | What it does |
|---|---|
| MainRoutine | Calls every routine in run order. Each output is written in one place only. |
| R_Analog | Scaling, bad signal, high and high-high alarms with hysteresis. |
| R_Trips | 2 s delay on the high-high switch, high-high trip. |
| R_Mode | Manual latch, auto pump-down cycle, lead swap, lag request. |
| R_Seq | Batch sequence with a 60 s timeout on every step. |
| R_P101A / R_P101B | One routine per pump: run request, motor block, output. |
| R_XV | Inlet valve. |
| R_Horn | The horn, one branch per cause. |
| R_Sim | Field simulation for testing without hardware. Runs only when Sim_On = 1. |
| Motor_FTS (AOI) + Motor (UDT) | Reusable motor block: command, fail to start, fault latch, start counter. Used twice. |

Every output is written in one place only. `MainRoutine` holds only the calls, in run order.

## Files

| Path | What |
|---|---|
| `plc/TwoPumpTank.L5K` | The full program as a Studio 5000 import file (v33, Emulate 5570). Open it with File, Open in Logix Designer |
| `docs/pid.svg` | P&ID |
| `docs/io-list.md` | I/O list, 10 inputs and 4 outputs |
| `docs/control-narrative.md` | Control narrative |
| `docs/cause-and-effect.md` | Cause and effect chart |
| `docs/test-sheet.md` | Test sheet with results |
| `images/` | Screenshots taken online on the emulator |

## Test status

Tested on Logix Emulate on January 1, 2027: 10 of 14 tests run and passed, 4 still to run. See `docs/test-sheet.md`.

## Try it

1. Open `plc/TwoPumpTank.L5K` in Logix Designer v33 and download it to an Emulate 5570 controller in slot 3.
2. Go to Run mode. Set `HS_Auto` and `Sim_On` to 1.
3. Watch the cycles. Then break it: set `Sim_FailA`, `Sim_LT_Cut` or `Sim_Stuck` to 1.

## How this was built

I designed this project and wrote its first routines by hand. I used an AI assistant (Claude) to help complete the program, run the tests and write the documentation, and I reviewed the result.

Marouane Baid, Calgary. [marouanebaid.com](https://marouanebaid.com/)
