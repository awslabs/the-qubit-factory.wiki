### Learning Objectives
* The player is challenged produce the quantum equivalent of an XOR gate.
* This task can be accomplished using a similar construction to the classical case, replacing a controlled-inversion with the quantum CNOT (or controlled X-flip).
* A key difference from the classical XOR gate is that the qubits in the initial two channels must be returned to their original states, with the result stored in a separate third channel.

### Solution
1. A CNOT is performed from `A` to `B`, such that `B` now represents the XOR of `A` with `B`.
2. The state of `B` is transferred to `α` via a CNOT.
3. A second CNOT is performed from `A` to `B` in order to return `B` to its original state.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/b7f73f41-2cc0-48da-910c-48fe8dc0a5e6)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.D: Drive-by AND","tag":"adderC","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,5,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,78,-1,3,2,2,2,2,2,70,2,2,5,-1,4,2,2,70,2,6,-1,-1,4,2,2,2,2,70,68,70,5,3,70,6,-1,4,68,2,5,-1,4,6,-1,-1,-1,4,62,2,62,11,2,62,2,5,1,-1,-1,3,79,1,-1,-1,-1,-1,1,-1,-1,-1,3,2,2,2,11,6,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,77,-1,74,2,2,6,-1,-1,-1,-1,-1,-1,-1,78,2,2,2,76,77],"gates":[[13,13,"qCompare","free",0,0,0,3,-1],[18,5,"qCompare","free",0,0,0,2,-1],[18,8,"qCompare","free",1,3.14159265359,0,4,-1],[0,0,"qCreate","free",1,0,0,1,95],[0,13,"qCreate","free",3,1,0,1,95],[2,13,"qCreate","free",0,0,0,0,96],[18,0,"qCreate","free",1,0,0,2,95],[18,13,"qCreate","free",3,1,0,2,95],[17,13,"qCreate","free",2,2,0,2,95],[7,6,"qControl","free",0,0,0,0,-1],[7,7,"qFlip","free",0,1.570796326795,0,0,-1],[7,7,"qFlip","free",0,1.570796326795,1,0,-1],[6,7,"qControl","free",0,0,0,0,-1],[6,8,"rotate","free",0,1.570796326795,0,0,-1],[6,8,"rotate","free",0,0.785398163397,1,0,-1],[8,7,"qControl","free",0,0,0,0,-1],[8,8,"rotate","free",0,4.712388980385,0,0,-1],[8,8,"rotate","free",0,0.785398163397,1,0,-1],[11,7,"qControl","free",0,0,0,0,-1],[11,8,"rotate","free",0,1.570796326795,0,0,-1],[11,8,"rotate","free",0,0.785398163397,1,0,-1],[15,6,"qControl","free",0,0,0,0,-1],[15,7,"qFlip","free",0,1.570796326795,0,0,-1],[15,7,"qFlip","free",0,1.570796326795,1,0,-1]]}
```
