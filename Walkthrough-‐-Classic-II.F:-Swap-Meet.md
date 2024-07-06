### Learning Objectives
* The level requires players to swap the state of two bits using logic gates, so could be considered an advanced exercise in Boolean logic.
* The intended solution reproduces the _XOR swap algorithm_, an algorithm used in classical computing that can swap two variables without using a temporary variable.
* Although the _XOR swap algorithm_ has limited practical usage on modern CPUs, the quantum version (presented later) is much more useful given that qubits cannot simply be copied as bits can.

### Solution
This solution implements a basic repetition code of length-3.
1. The initial bit stream is duplicated into two additional copies.
2. The three streams are then sent through the noisy channel in parallel.
3. The machinery then determines and outputs the majority value from each triplet of bits.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/24df4533-315c-47e3-bc90-ba1d4d824231)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CII.F: Swap Meet","tag":"classPuzzle7","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,23,25,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,91,-1,23,44,22,22,22,22,40,22,52,22,40,22,22,22,22,44,26,-1,-1,24,44,22,22,22,22,52,22,42,22,52,22,22,22,22,44,25,-1,24,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,94,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57],"gates":[[0,0,"cCreate","free",1,0,0,1,44],[0,13,"cCreate","free",3,1,0,1,44],[18,13,"cCreate","free",3,0,0,2,44],[18,0,"cCreate","free",1,1,0,2,44],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[2,6,"cCombine","free",0,0,0,1,-1],[2,7,"cCombine","free",0,0,0,1,-1],[16,6,"cCombine","free",0,0,0,1,-1],[16,7,"cCombine","free",0,0,0,1,-1],[7,6,"switch","free",0,1,0,1,-1],[9,7,"switch","free",2,1,0,1,-1],[11,6,"switch","free",0,1,0,1,-1],[11,7,"cInvert","free",0,1,0,0,-1],[11,7,"cInvert","free",0,0,1,0,-1],[9,6,"cInvert","free",0,1,0,0,-1],[9,6,"cInvert","free",0,0,1,0,-1],[7,7,"cInvert","free",0,1,0,0,-1],[7,7,"cInvert","free",0,0,1,0,-1]]}
```



 