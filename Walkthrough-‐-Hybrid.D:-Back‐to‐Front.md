### Learning Objectives
* The player is challenged to transform qubits in a specified manner, but with the restriction that these qubits can only act as control for other quantum gates.
* The successful completion of this task realizes a key component of the Bernstein–Vazirani algorithm (utilized later in level H.D+).

### Solution
1. The measurement component on the top rail is set (slightly) closer to anti-alignment with the input qubits. This setting increases the odds of returning a `1` measurement to 69% as desired.
2. On the bottom rail, the first measurement is set to return a 50-50 result. The second two measurements return 50-50 and 0-100 results. This produces the desired 75% of the final measurement results in the `1` state.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/dee28add-e58c-42c9-888f-7c9a04b927bf)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"H.D: Back-to-front","tag":"quantChallengeG","version":"v1.1.2","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,2,70,2,2,2,2,2,70,2,2,2,2,2,78,-1,-1,-1,54,85,2,68,84,-1,54,85,2,68,2,84,-1,-1,-1,-1,-1,24,22,22,42,22,22,22,22,22,42,22,22,22,26,-1,-1,-1,-1,24,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,0,44],[18,5,"qCompare","free",0,3.14159265359,0,2,-1],[18,0,"qCreate","free",1,0,0,2,44],[6,5,"qControl","free",0,0.785398163397,0,0,-1],[12,5,"qControl","free",0,1.570796326795,0,0,-1],[0,13,"cCreate","free",3,0,0,1,44],[6,6,"qFlip","free",0,1.570796326795,0,0,-1],[6,6,"qFlip","free",0,0.785398163397,1,0,-1],[12,6,"qFlip","free",0,1.570796326795,0,0,-1],[12,6,"qFlip","free",0,0.785398163397,1,0,-1],[14,6,"trash","free",0,0.785398163397,0,0,-1],[4,6,"upgrade","free",0,1.570796326795,0,0,-1],[7,6,"trash","free",0,0.785398163397,0,0,-1],[3,6,"cCreate","free",0,0,0,0,-1],[9,6,"cCreate","free",0,0,0,0,-1],[4,7,"switch","free",2,1,0,1,-1],[4,6,"upgrade","free",0,4.712388980385,1,0,-1],[10,7,"switch","free",2,0,0,1,-1],[10,6,"upgrade","free",0,4.712388980385,0,0,-1],[10,6,"upgrade","free",0,1.570796326795,1,0,-1]]}
```
