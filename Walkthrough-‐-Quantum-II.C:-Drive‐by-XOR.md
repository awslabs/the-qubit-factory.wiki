### Learning Objectives
* The player is challenged produce the quantum equivalent of an XOR gate.
* This task can be accomplished using a similar construction to the classical case, replacing a controlled-inversion with the quantum CNOT (or controlled X-flip).
* A key difference from the classical XOR gate is that the qubits in the initial two channels must be returned to their original states, with the result stored in a separate third channel.

### Solution
1. A CNOT is performed from `A` to `B`, such that `B` now represents the XOR of `A` with `B`.
2. The state of `B` is transferred to `α` via a CNOT.
3. A second CNOT is performed from `A` to `B` in order to return `B` to its original state.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/c20950a3-d61b-43b4-b9e8-c5df1b8e4e4a)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.C: Drive-by XOR","tag":"adderB","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,5,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,78,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3,70,2,2,2,2,2,70,6,-1,-1,-1,-1,-1,4,2,2,2,2,2,68,2,2,70,2,2,68,2,2,2,2,2,79,1,-1,-1,-1,-1,4,2,2,2,68,2,2,2,5,-1,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,77,-1,74,2,2,6,-1,-1,-1,-1,-1,-1,-1,78,2,2,2,76,77],"gates":[[13,13,"qCompare","free",0,3.14159265359,0,3,-1],[18,5,"qCompare","free",0,3.14159265359,0,2,-1],[18,8,"qCompare","free",1,0,0,4,-1],[0,0,"qCreate","free",1,0,0,1,95],[0,13,"qCreate","free",3,1,0,1,95],[2,13,"qCreate","free",0,0,0,0,96],[18,0,"qCreate","free",1,0,0,2,95],[18,13,"qCreate","free",3,1,0,2,95],[17,13,"qCreate","free",2,2,0,2,95],[6,7,"qControl","free",0,0,0,0,-1],[12,7,"qControl","free",0,0,0,0,-1],[6,8,"qFlip","free",0,1.570796326795,0,0,-1],[6,8,"qFlip","free",0,1.570796326795,1,0,-1],[12,8,"qFlip","free",0,1.570796326795,0,0,-1],[12,8,"qFlip","free",0,1.570796326795,1,0,-1],[9,8,"qControl","free",0,0,0,0,-1],[9,9,"qFlip","free",0,1.570796326795,0,0,-1],[9,9,"qFlip","free",0,1.570796326795,1,0,-1]]}
```
