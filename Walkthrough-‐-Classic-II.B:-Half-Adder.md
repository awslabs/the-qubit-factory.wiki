### Learning Objectives
* This level requires players to form `XOR` and `AND` logic gates.
* Usage of these gates will be pivotal in solving later challenges (and is pivotal to classical computing in general).
* This particular setup also forms a half-adder, with is the key sub-routine of a binary adder.

### Solution
1. The `XOR` is formed from a control acting with an inversion gate.
2. The `AND` is formed from a control acting with a re-zero gate.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/b21297b6-cf38-4d0e-b0f7-d12aa09ad180)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CII.B: Half Adder","tag":"classPuzzle2","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,23,22,22,22,40,25,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,91,-1,24,22,48,52,31,22,22,22,22,22,22,22,22,22,22,22,26,-1,-1,21,-1,21,-1,23,40,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,26,-1,23,22,22,52,22,22,22,22,22,22,22,22,22,22,22,94,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57],"gates":[[0,0,"cCreate","free",1,0,0,1,94],[0,13,"cCreate","free",3,1,0,1,94],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[18,0,"cCreate","free",1,2,0,2,94],[18,13,"cCreate","free",3,3,0,2,94],[4,5,"switch","free",0,1,0,1,-1],[4,6,"cInvert","free",0,1,0,0,-1],[4,6,"cInvert","free",0,0,1,0,-1],[3,6,"cSplit","free",0,0,0,0,-1],[6,7,"switch","free",0,0,0,1,-1],[6,8,"cInvert","free",0,0,0,1,-1],[6,8,"cInvert","free",0,1,1,1,-1],[7,7,"trash","free",0,0.785398163397,0,0,-1]]}
```



 