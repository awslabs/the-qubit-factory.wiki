### Learning Objectives:
* The level requires players to merge then unmerge a stream of bits.
* This is the first serious challenge that players will face: requiring them to employ proper use of combiners, control and creation gates.

### Solution:
1. (Left) Bits are merged into a single line with a sync (to ensure a proper zip merge) and a combiner. Delays are also used to prevent system clogging.
2. (Right) A creation gate is configured to produce alternating bits (0,1,0,1...). These are fed into a control (acting on a combiner) to separate every second bit into a new line.

 