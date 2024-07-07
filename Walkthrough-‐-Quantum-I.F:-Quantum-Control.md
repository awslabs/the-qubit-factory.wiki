### Learning Objectives
* This level is intended to introduce the quantum version of the control and its usage in conjunction with a rotation gate.
* Players are challenged to rotate one set of qubits conditional on the state of a second set of qubits. 

### Solution
1. The device rotates the qubits from input `B` if the qubits from input `A` are in the `-Z` eigenstate, which produces the desired result.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/ff5880d1-e49b-486c-85da-f3ae267862fc)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.F: Quantum Control","tag":"quant5","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,2,2,2,70,84,-1,4,2,2,2,2,2,2,78,-1,-1,-1,-1,-1,-1,-1,4,62,2,2,6,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,2,2,6,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,1,94],[0,13,"qCreate","free",3,1,0,1,94],[18,5,"qCompare","free",0,1.570796326795,0,2,-1],[18,0,"qCreate","free",1,2,0,2,94],[8,5,"qControl","free",0,0,0,0,-1],[9,5,"trash","free",0,0.785398163397,0,0,-1],[8,6,"rotate","free",0,3.14159265359,0,0,-1],[8,6,"rotate","free",0,0.785398163397,1,0,-1]]}
```
