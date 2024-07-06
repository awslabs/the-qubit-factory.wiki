### Learning Objectives
* The level requires players to separate out every third bit from a stream.
* This requires the player to think creatively; while a creation gate set on alternating (`0`,`1`,`0`,`1`...) can easily separate out every second bit, a different strategy is needed here.

### Solution
1. A set of three bits is created (`0`,`0`,`1`).
2. These bits propagate around a closed loop containing a control.
3. The control direct bits to the two exits via a combiner.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/f763d16a-b077-4e9f-8595-a75568d5d25e)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CII.D: Ternary","tag":"classPuzzle5","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,24,22,22,22,22,22,22,22,22,22,25,21,23,22,22,22,22,22,22,47,22,22,22,22,22,22,22,22,25,23,91,-1,-1,-1,-1,54,44,44,42,25,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,54,52,22,26,23,22,26,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,94,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57],"gates":[[0,0,"cCreate","free",1,0,0,1,54],[18,0,"cCreate","free",1,1,0,2,36],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[18,13,"cCreate","free",3,2,0,2,18],[7,6,"switch","free",2,0,0,1,-1],[6,6,"cCombine","free",0,0,0,0,-1],[5,6,"cCombine","free",0,0,0,0,-1],[4,6,"cCreate","free",0,0,0,0,2],[3,7,"cInvert","free",0,0,0,0,-1],[2,7,"cCreate","free",0,0,0,0,1],[7,5,"cCombine","free",3,0,0,0,-1],[7,5,"cCombine","free",0,0,1,0,-1]]}
```



 