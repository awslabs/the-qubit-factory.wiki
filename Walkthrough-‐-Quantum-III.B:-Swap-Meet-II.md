### Learning Objectives
* The level requires players to swap the state of two qubits using gates.
* This swap protocol is useful is many existing realizations of quantum computers, in particular for architectures where each qubit occupies a fixed location and cannot be moved. 

### Solution
1. Three `CNOT` gates are composed together, replicating the solution used for classical bits in level CII.F.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/adf1b97a-aff6-4a12-b0e7-be383a5e8989)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QIII.B: Swap Meet II","tag":"quantChallengeE","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,5,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,78,-1,3,64,2,2,2,2,70,2,68,2,70,2,2,2,2,64,6,-1,-1,4,64,2,2,2,2,68,2,72,2,68,2,2,2,2,64,5,-1,4,6,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,3,79,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77],"gates":[[0,0,"qCreate","free",1,0,0,1,44],[0,13,"qCreate","free",3,1,0,1,44],[18,0,"qCreate","free",1,1,0,2,44],[18,13,"qCreate","free",3,0,0,2,44],[18,5,"qCompare","free",0,2.356194490192,0,2,-1],[18,8,"qCompare","free",1,4.712388980385,0,4,-1],[2,6,"qCombine","free",0,0,0,1,-1],[2,7,"qCombine","free",0,0,0,1,-1],[16,6,"qCombine","free",0,0,0,1,-1],[16,7,"qCombine","free",0,0,0,1,-1],[7,6,"qControl","free",0,0,0,0,-1],[9,7,"qControl","free",2,0,0,0,-1],[11,6,"qControl","free",0,0,0,0,-1],[7,7,"qFlip","free",0,1.570796326795,0,0,-1],[7,7,"qFlip","free",0,0.785398163397,1,0,-1],[9,6,"qFlip","free",0,1.570796326795,0,0,-1],[9,6,"qFlip","free",0,0.785398163397,1,0,-1],[11,7,"qFlip","free",0,1.570796326795,0,0,-1],[11,7,"qFlip","free",0,0.785398163397,1,0,-1]]}
```
