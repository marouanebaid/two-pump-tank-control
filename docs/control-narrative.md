# Control narrative

## 1. The process

Liquid enters tank T-101 through the inlet valve XV-101. Two pumps, P-101A and P-101B, empty the tank to export. Three level switches and one level transmitter watch the tank.

## 2. Manual mode

HS_Auto = 0. PB_Start starts P-101A and it stays running after the button is released. PB_Stop stops it. The low level switch must be healthy to start.

## 3. Auto pump-down

HS_Auto = 1. When LSH_101 turns on, the lead pump starts. It runs until LSL_101 drops to 0. That is one pump-down cycle. The Start button does nothing in Auto.

## 4. Lead and lag

The lead pump swaps at the end of each cycle: A, then B, then A. If the level reaches high-high, the lag pump runs too, until the low level stops both. If the lead pump is in fault, the other pump takes its place.

## 5. Pump fail to start

Run command on and no running feedback after 5 s: latch the pump fault, drop its command, sound the horn. The fault stays until PB_Reset. Every start is counted.

## 6. Level measurement

LT_101 4 to 20 mA becomes 0 to 100 %. High alarm at 80 %, clears at 75 %. High-high alarm at 90 %, clears at 85 %. Below 3.8 mA the signal is bad and an alarm is raised.

## 7. High-high protection

LSHH_101 on for 2 s, or the high-high alarm from the transmitter: close XV_101 and sound the horn. Otherwise XV_101 is open.

## 8. Batch sequence

When the sequence is enabled it owns the valve and the pumps. Step 0 idle, Start goes to step 1. Step 1 fills to 70 %. Step 2 holds 10 s. Step 3 pumps down until the low switch drops, then back to step 0. Each step has 60 s; on a timeout everything goes off, the horn sounds and the step number is kept until Reset.

