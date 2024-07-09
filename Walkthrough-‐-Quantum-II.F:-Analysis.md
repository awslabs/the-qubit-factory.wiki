### Learning Objectives
* The player is challenged undo a (hidden) unitary gate acting to entangle a pair of qubits.
* Successful completion of this task requires players to explore different basis representations and understand the action of controlled-flips. 

### Solution
1. A single controlled-flip is used to disentangle each channel. The axis of the control can be determined by finding the basis where the entangled states only have two non-zero coefficients.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/91b02986-7de1-44a0-914b-24be58ecd712)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.F: Analysis","tag":"quantChallengeB","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,74,2,2,68,2,2,68,2,84,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,72,2,2,72,2,2,2,2,2,2,2,2,2,2,78,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,68,2,2,70,2,2,2,2,2,2,2,2,2,2,79,1,74,2,2,72,2,2,68,2,84,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77],"gates":[[18,0,"qCreate","free",1,0,0,2,94],[18,13,"qCreate","free",3,1,0,2,94],[18,5,"qCompare","free",0,5.890486225481,0,2,-1],[18,8,"qCompare","free",1,3.926990816987,0,4,-1],[4,9,"qControl","free",2,1.570796326795,0,0,-1],[4,8,"qFlip","free",0,2.356194490192,0,0,-1],[4,8,"qFlip","free",0,0.785398163397,1,0,-1],[1,4,"qCreate","free",0,0,0,0,-1],[4,5,"qControl","free",2,0.785398163397,0,0,-1],[1,9,"qCreate","free",0,0,0,0,-1],[4,4,"qFlip","free",0,1.570796326795,0,0,-1],[4,4,"qFlip","free",0,0.785398163397,1,0,-1],[0,0,"qCreate","free",1,0,0,4,94],[0,13,"qCreate","free",3,1,0,4,94],[7,8,"qControl","free",0,2.356194490192,0,0,-1],[7,9,"qFlip","free",0,1.570796326795,0,0,-1],[7,9,"qFlip","free",0,0.785398163397,1,0,-1],[9,9,"trash","free",0,0.785398163397,0,0,-1],[7,5,"qControl","free",2,0.785398163397,0,0,-1],[7,4,"qFlip","free",0,1.570796326795,0,0,-1],[7,4,"qFlip","free",0,1.570796326795,1,0,-1],[9,4,"trash","free",0,0.785398163397,0,0,-1]]}
```
