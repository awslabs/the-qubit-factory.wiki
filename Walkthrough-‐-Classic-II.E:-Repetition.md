### Learning Objectives
* The level requires players to implement a classical error correction code to transmit a stream of bits through a noisy channel while maintaining high fidelity.
* Such error correction codes are essential in virtually all forms of modern digital communication.

### Solution
This solution implements a basic repetition code of length-3.
1. The initial bit stream is duplicated into two additional copies.
2. The three streams are then sent through the noisy channel in parallel.
3. The machinery then determines and outputs the majority value from each triplet of bits.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/861f1af5-1b57-4c00-b2a5-c2c5900a3249)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CII.E: Repetition","tag":"classPuzzle6","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,84,-1,-1,-1,-1,-1,-1,21,21,-1,24,22,22,22,52,22,22,22,22,47,22,22,22,25,-1,-1,21,23,22,48,22,22,22,52,22,52,22,40,42,84,-1,-1,44,22,22,91,-1,-1,23,22,22,22,52,22,42,22,45,22,22,22,22,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,52,-1,-1,-1,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,52,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"cCreate","free",1,0,0,1,494],[18,0,"cCreate","free",1,0,0,2,494],[18,5,"compare","free",0,0.785398163397,0,2,-1],[6,12,"cInvert","free",0,0,0,3,-1],[6,11,"cInvert","free",0,0,0,3,-1],[6,10,"cInvert","free",0,0,0,3,-1],[6,9,"cInvert","free",0,0,0,3,-1],[6,7,"cInvert","free",0,0,0,3,-1],[6,8,"cInvert","free",0,0,0,3,-1],[6,6,"cInvert","free",0,0,0,3,-1],[6,5,"cInvert","free",0,0,0,3,-1],[6,4,"cInvert","free",0,0,0,3,-1],[6,3,"cInvert","free",0,0,0,3,-1],[6,2,"cInvert","free",0,0,0,3,-1],[6,1,"cInvert","free",0,0,0,3,-1],[15,5,"cCombine","free",0,0,0,0,-1],[2,5,"cSplit","free",0,0,0,0,-1],[8,6,"switch","free",2,1,0,1,-1],[10,5,"switch","free",0,1,0,1,-1],[11,5,"switch","free",2,0,0,1,-1],[12,5,"trash","free",0,0.785398163397,0,0,-1],[11,3,"trash","free",0,0.785398163397,0,0,-1],[10,7,"trash","free",0,0.785398163397,0,0,-1],[10,6,"cCombine","free",0,0,0,0,-1],[10,6,"cCombine","free",1,0,1,0,-1],[11,4,"cCombine","free",3,0,0,0,-1],[11,4,"cCombine","free",0,0,1,0,-1],[8,5,"cInvert","free",0,1,0,0,-1],[8,5,"cInvert","free",0,0,1,0,-1]]}
```



 