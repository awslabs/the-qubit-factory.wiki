### Learning Objectives:
* The level requires players to merge then unmerge a stream of bits.
* This is the first serious challenge that players will face: requiring them to employ proper use of combiners, control and creation gates.

### Solution:
1. (Left) Bits are merged into a single line with a sync (to ensure a proper zip merge) and a combiner. Delays are also used to prevent system clogging.
2. (Right) A creation gate is configured to produce alternating bits (0,1,0,1...). These are fed into a control (acting on a combiner) to separate every second bit into a new line.

![Solution](https://github.com/awslabs/the-qubit-factory/blob/main/images/CIIA.png)

Level File (copy then paste into Qubit Factory)
```javascript
 {"name":"CII.A: Bandwidth","tag":"classPuzzle1","version":"v0.4.0","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,23,25,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,22,22,22,22,22,91,-1,23,89,80,44,22,22,22,22,44,22,22,44,22,22,25,-1,-1,-1,-1,24,89,82,26,-1,-1,-1,-1,-1,-1,54,42,84,-1,21,-1,-1,-1,24,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,22,94,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57],"gates":[[9,6,"cCombine","free",0,0,0,1,-1],[18,0,"cCreate","free",1,0,0,2,94],[18,13,"cCreate","free",3,1,0,2,94],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[11,7,"cCreate","free",0,1,0,0,-1],[12,7,"switch","free",2,1,0,1,-1],[12,6,"cCombine","free",3,0,0,0,-1],[12,6,"cCombine","free",0,0,1,0,-1],[13,7,"trash","free",0,0.785398163397,0,0,-1],[0,0,"cCreate","free",1,0,0,1,94],[0,13,"cCreate","free",3,1,0,1,94],[2,6,"delay","free",0,0,0,5,-1],[2,7,"delay","free",0,0,0,5,-1],[3,6,"sync","free",0,0.785398163397,0,0,-1],[3,7,"sync","free",2,0,0,0,-2],[4,6,"cCombine","free",0,0,0,0,-1]]}
```



 