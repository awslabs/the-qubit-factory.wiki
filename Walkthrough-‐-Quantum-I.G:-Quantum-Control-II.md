### Learning Objectives
* This level is intended to introduce the quantum version of the control and its usage in conjunction with a flip gate.
* Players are challenged to add the rotational states on pairs of qubits. 

### Solution
1. The factory implements both `X` and `Z` flips on the `B` input qubit contingent on the `A` input qubits being in the `-Z` eigenstate. 

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/10580171-2d77-4803-9c92-feb3008a386f)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.G: Quantum Control II","tag":"quant6","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,2,2,2,70,2,70,84,-1,-1,-1,-1,-1,4,78,-1,-1,-1,-1,-1,-1,-1,4,68,2,68,2,2,2,2,2,2,6,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,2,2,6,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,1,94],[0,13,"qCreate","free",3,1,0,1,94],[18,5,"qCompare","free",0,0,0,2,-1],[18,0,"qCreate","free",1,2,0,2,94],[8,5,"qControl","free",0,0,0,0,-1],[8,6,"qFlip","free",0,0,0,0,-1],[8,6,"qFlip","free",0,0.785398163397,1,0,-1],[10,5,"qControl","free",0,0,0,0,-1],[11,5,"trash","free",0,0.785398163397,0,0,-1],[10,6,"qFlip","free",0,1.570796326795,0,0,-1],[10,6,"qFlip","free",0,0,1,0,-1]]}
```
