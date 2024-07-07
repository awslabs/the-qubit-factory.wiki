### Learning Objectives
* The player is challenged to inter-convert between bits and qubits, with the purpose of teaching the usage of measurement and bit-to-qubit components.
* Importantly, the input qubits are all aligned on a common axis otherwise the inter-conversion would not be possible.

### Solution
1. Bits are converted to qubits via the bit-to-qubit components.
2. Qubits are converted to bits via the measurement components.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/4b96f8bb-d443-4102-b574-7ad65f525d48)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.B: Wires Crossed","tag":"quant2","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,24,22,22,85,2,2,2,2,64,2,2,2,60,84,-1,-1,-1,21,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,21,23,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,22,22,22,91,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,5,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,79,1,3,2,2,60,84,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,1,-1,-1,-1,23,22,22,22,22,44,22,22,85,6,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77],"gates":[[9,10,"cCombine","free",0,0,0,1,-1],[9,3,"qCombine","free",0,0,0,1,-1],[0,13,"qCreate","free",3,0,0,1,44],[18,13,"qCreate","free",3,0,0,2,44],[0,0,"cCreate","free",1,0,0,1,44],[18,0,"cCreate","free",1,0,0,2,44],[4,3,"upgrade","free",0,0,0,0,-1],[13,3,"measure","free",0,0,0,0,-1],[14,3,"trash","free",0,0.785398163397,0,0,-1],[18,5,"compare","free",0,0.785398163397,0,2,-1],[12,10,"upgrade","free",0,1.570796326795,0,0,-1],[18,8,"qCompare","free",1,1.570796326795,0,4,-1],[4,9,"measure","free",0,1.570796326795,0,0,-1],[5,9,"trash","free",0,0.785398163397,0,0,-1]]}
```
