### Learning Objectives
* The player is given input qubits initialized to random states and challenged to output qubits in the `+Z` eigenstate.
* Player should gain understanding that this task impossible with gates alone since quantum gates are reversible (and this task represents an irreversible process).
* However, players should understand that measurements, although producing probabilistic outcomes, always produce qubits that are either aligned or anti-aligned with the measurement axis.

### Solution
1. A measurement is taken on the Z axis, which produces either `+Z` or `-Z` eigenstates.
2. Qubits are then flipped conditional on the first measurement outcome, which produces the uniform `+Z` eigenstates as desired.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/f166b20a-4f29-475c-8ce7-e63512ff85bb)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.E: Straight Shooter II","tag":"quant4","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,84,4,5,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,2,2,5,43,69,3,2,2,2,2,2,2,2,78,-1,-1,-1,-1,-1,-1,-1,3,60,6,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,1,44],[18,0,"qCreate","free",1,1,0,2,44],[18,5,"qCompare","free",0,0,0,2,-1],[8,6,"measure","free",0,0,0,0,-1],[8,5,"switch","free",3,1,0,1,-1],[9,5,"qFlip","free",1,0.785398163397,0,1,-1],[9,5,"qFlip","free",1,1.570796326795,1,0,-1],[8,4,"trash","free",0,0.785398163397,0,0,-1]]}
```
