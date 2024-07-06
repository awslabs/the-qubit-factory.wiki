### Learning Objectives
* The level requires players to implement a classical error correction code to transmit a stream of bits through a noisy channel while maintaining high fidelity.
* Such error correction codes are essential in virtually all forms of modern digital communication.

### Solution
This solution implements a basic repetition code of length-3.
1. The initial bit stream is duplicated into two additional copies.
2. The three streams are then sent through the noisy channel in parallel.
3. The machinery then determines and outputs the majority value from each triplet of bits.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/f763d16a-b077-4e9f-8595-a75568d5d25e)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CII.D: Ternary","tag":"classPuzzle5","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,24,22,22,22,22,22,22,22,22,22,25,21,23,22,22,22,22,22,22,47,22,22,22,22,22,22,22,22,25,23,91,-1,-1,-1,-1,54,44,44,42,25,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,54,52,22,26,23,22,26,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,94,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57],"gates":[[0,0,"cCreate","free",1,0,0,1,54],[18,0,"cCreate","free",1,1,0,2,36],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[18,13,"cCreate","free",3,2,0,2,18],[7,6,"switch","free",2,0,0,1,-1],[6,6,"cCombine","free",0,0,0,0,-1],[5,6,"cCombine","free",0,0,0,0,-1],[4,6,"cCreate","free",0,0,0,0,2],[3,7,"cInvert","free",0,0,0,0,-1],[2,7,"cCreate","free",0,0,0,0,1],[7,5,"cCombine","free",3,0,0,0,-1],[7,5,"cCombine","free",0,0,1,0,-1]]}
```



 