### Learning Objectives
* The player is challenged understand the probabilistic outcome of measurements on qubits. 
* This level also serves as a tutorial for the state analyzer and its use in calculating expected values °. 

### Solution
1. The measurement component on the top rail is set (slightly) closer to anti-alignment with the input qubits. This setting increases the odds of returning a `1` measurement to 69% as desired.
2. On the bottom rail, the first measurement is set to return a 50-50 result. The second two measurements return 50-50 and 0-100 results. This produces the desired 75% of the final measurement results in the `1` state.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/6340b01a-2361-4c68-a8d2-452a7240dd51)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.C: Dice Roll","tag":"quant3A","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,24,22,25,-1,-1,-1,-1,-1,-1,-1,3,2,2,2,2,2,2,2,2,60,84,23,22,22,22,22,22,22,96,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,2,2,2,2,60,5,4,60,84,24,22,22,22,96,1,-1,-1,-1,-1,-1,-1,-1,-1,43,65,6,44,22,26,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,84,3,2,60,84,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[18,5,"cOneCompare","free",0,0,0,0,0],[18,8,"cOneCompare","free",0,0,0,0,0],[0,0,"qCreate","free",1,0,0,0,994],[9,5,"measure","free",0,4.319689898686,0,0,-1],[10,5,"trash","free",0,0.785398163397,0,0,-1],[0,13,"qCreate","free",3,0,0,0,994],[9,8,"measure","free",0,1.570796326795,0,0,-1],[9,9,"switch","free",3,1,0,1,-1],[10,9,"qCombine","free",0,0,0,0,-1],[10,9,"qCombine","free",1,0,1,0,-1],[9,10,"trash","free",0,0.785398163397,0,0,-1],[12,8,"measure","free",0,0,0,0,-1],[12,10,"measure","free",0,1.570796326795,0,0,-1],[12,9,"cCombine","free",0,0,0,0,-1],[13,8,"trash","free",0,0.785398163397,0,0,-1],[13,10,"trash","free",0,0.785398163397,0,0,-1]]}
```
