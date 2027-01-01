# Test sheet

Platform: Studio 5000 Logix Designer v33 with Logix Emulate 5570, field simulation routine `R_Sim`. Run on January 1, 2027.

| No. | Test | Steps | Expected | Result |
|---|---|---|---|---|
| T1 | Auto pump-down | Auto on, simulation on. Let the level rise to the high switch. | Lead pump A starts at LSH and runs until LSL drops. | Pass |
| T2 | Lead swap | Let three cycles run. | Cycle 1 runs A, cycle 2 runs B, cycle 3 runs A. | Pass |
| T3 | Fail to start and takeover | Break the P-101A feedback (Sim_FailA) while A is lead. | After 5 s: PumpA.Fault latched, A command dropped, B takes over. | Pass |
| T4 | High and high-high level | Break both feedbacks so the tank keeps filling. | LAH at 80 %, LAHH at 90 %, XV-101 closes and the level stops rising. | Pass |
| T5 | Reset and lag pump | Restore both feedbacks, press PB_Reset. | Faults clear. Lead and lag pumps both run until the low switch. | Pass |
| T6 | Bad signal | Cut the transmitter wire (Sim_LT_Cut). | LT_101 = 0 mA, LT_101_Bad on, horn on. | Pass |
| T7 | Manual seal-in and stop | Auto off. Pulse PB_Start, then drop PB_Stop to 0. | P-101A keeps running after Start is released and stops on Stop. | Pass |
| T8 | Sequence, full cycle | Enable the sequence, pulse PB_Start. | Step 1 fill to 70 %, step 2 hold 10 s, step 3 pump down, back to step 0. | Pass |
| T9 | Sequence step timeout | Freeze the level (Sim_Stuck) and start the sequence. | After 60 s in step 1: Seq_Fault on, Seq_FaultStep = 1, valve closed. | Pass |
| T10 | Scaling | Read LT_101 and LT_101_Pct together. | 18.43 mA shows 90.2 %. | Pass |
| T11 | High-high switch delay | Blip LSHH_101 for 1 s, then hold it 2 s. | No trip on the blip, trip after 2 s. | Not run yet |
| T12 | Alarm hysteresis | Drop the level from 90 % to 79 %, then to 74 %. | LAH stays on at 79 %, clears under 75 %. | Not run yet |
| T13 | Start counter | Count pump starts over three cycles. | PumpA.Starts and PumpB.Starts go up by one per start. | Not run yet |
| T14 | Start button in Auto | Auto on, pulse PB_Start. | Nothing happens. | Not run yet |

10 passed, 4 not run yet.
