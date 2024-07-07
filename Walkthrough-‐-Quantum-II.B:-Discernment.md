### Learning Objectives
* The player is challenged distinguish between `+Z` and `+X` eigenstates, while given two copies of each state. 
* This level serves as an introduction to state tomography; by utilizing a measurement outcome on the first copy of each state the axis of measurement on the second copy can be adjusted to maximize the likelihood of distinguishing the eigenstates.

### Solution
1. The measurement component on the top rail is set (slightly) closer to anti-alignment with the input qubits. This setting increases the odds of returning a `1` measurement to 69% as desired.
2. On the bottom rail, the first measurement is set to return a 50-50 result. The second two measurements return 50-50 and 0-100 results. This produces the desired 75% of the final measurement results in the `1` state.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/43c7f25d-bfc8-46b3-ab72-757243c42ab7)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.B: Discernment","tag":"measure","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,1,-1,-1,-1,-1,-1,-1,24,22,25,-1,-1,-1,-1,-1,-1,-1,-1,21,3,2,2,2,2,2,2,60,5,23,22,22,22,22,22,22,22,22,91,-1,-1,-1,-1,-1,-1,24,42,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,2,60,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,1,294],[0,13,"qCreate","free",3,0,0,1,294],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,0,"cCreate","free",1,0,0,2,294],[6,8,"measure","free",0,5.497787143782,0,0,-1],[7,8,"trash","free",0,0.785398163397,0,0,-1],[7,6,"switch","free",2,0,0,1,-1],[7,5,"measure","free",0,0,0,0,-1],[7,5,"measure","free",0,4.712388980385,1,0,-1],[8,6,"trash","free",0,0.785398163397,0,0,-1]]}
```
