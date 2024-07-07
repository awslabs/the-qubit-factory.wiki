### Learning Objectives
* The player is challenged to convert a stream of qubits into bits and then back into the original qubits.
* The inputs qubits are either in the `+Z` or `+X` eigenstates, hence this demonstrates to the player a situation where different qubit states cannot be perfectly distinguished.

### Solution
1. An initial measurement is set at -45&deg
2. On the bottom rail, the first measurement is set to return a 50-50 result. The second two measurements return 50-50 and 0-100 results. This produces the desired 75% of the final measurement results in the `1` state.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/5192a91e-ab67-4a3f-bd2c-7a10a3bce6eb)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.D: Lossy","tag":"quant3","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,60,84,-1,-1,-1,-1,-1,74,62,2,2,2,2,78,-1,-1,-1,-1,-1,23,22,22,22,44,22,22,22,42,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,1,294],[18,0,"qCreate","free",1,0,0,2,294],[9,6,"cCombine","free",0,0,0,1,-1],[5,5,"measure","free",0,5.497787143782,0,0,-1],[6,5,"trash","free",0,0.785398163397,0,0,-1],[18,5,"qCompare","free",0,1.570796326795,0,2,-1],[13,6,"switch","free",2,1,0,1,-1],[13,5,"rotate","free",0,0,0,0,-1],[13,5,"rotate","free",0,1.570796326795,1,0,-1],[12,5,"qCreate","free",0,0,0,0,-1],[14,6,"trash","free",0,0.785398163397,0,0,-1]]}
```
