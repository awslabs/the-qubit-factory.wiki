### Learning Objectives
* The player is challenged to prepare a two-qubit state such that matching measurements on both qubits will always give matching results (regardless of the measurement settings).
* A solution to this level is to prepared a maximally entangled state, specifically an even superposition (↑↑ + ↓↓).

### Solution
1. Two lines of qubits in the `+Z` state are created.
2. Qubits on the top line are transformed to the `+X` state via a flip gate oriented at 45° (equivalent to a Hadamard gate).
3. A CNOT gate is then applied to generate the maximally entangled state.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/4a08f81c-ee35-4e44-8644-d096a8367bd6)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.E: Lock and Key","tag":"entChallengeA","version":"v1.1.2","tiles":[-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,22,25,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,64,60,84,23,52,22,91,-1,-1,-1,-1,-1,-1,-1,74,68,70,6,-1,84,42,25,24,42,84,-1,-1,-1,-1,-1,-1,-1,-1,74,2,68,5,-1,54,40,26,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3,2,64,60,84,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[18,5,"compare","free",0,0.785398163397,0,2,-1],[17,6,"trash","free",0,0.785398163397,0,0,-1],[16,6,"switch","free",2,1,0,1,-1],[16,5,"cInvert","free",0,1,0,0,-1],[16,5,"cInvert","free",0,0,1,0,-1],[14,5,"trash","free",0,0.785398163397,0,0,-1],[14,8,"trash","free",0,0.785398163397,0,0,-1],[13,6,"switch","free",2,0,0,1,-1],[13,7,"switch","free",0,0,0,1,-1],[13,5,"measure","free",0,0,0,0,-1],[13,5,"measure","free",0,1.57079632679,1,0,-1],[13,8,"measure","free",0,0,0,0,-1],[13,8,"measure","free",0,1.57079632679,1,0,-1],[12,6,"trash","free",0,0.785398163397,0,0,-1],[12,7,"cCreate","free",0,2,0,0,-1],[12,5,"qCombine","free",0,0,0,1,-1],[12,8,"qCombine","free",0,0,0,1,-1],[18,0,"cCreate","free",1,0,0,2,94],[7,6,"qCreate","free",0,0,0,0,-1],[7,7,"qCreate","free",0,0,0,0,-1],[8,6,"qFlip","free",0,0.785398163397,0,0,-1],[9,7,"qFlip","free",0,1.570796326795,0,0,-1],[9,6,"qControl","free",0,0,0,0,-1],[9,7,"qFlip","free",0,1.570796326795,1,0,-1]]}
```
