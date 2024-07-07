### Learning Objectives
* The player is challenged understand the probabilistic outcome of measurements on qubits. 
* This level also serves as a tutorial for the state analyzer and its use in calculating expected values. 

### Solution
1. The measurement component on the top rail is set (slightly) closer to anti-alignment with the input qubits. This setting increases the odds of returning a `1` measurement to 69% as desired.
2. On the bottom rail, the first measurement is set to return a 50-50 result. The second two measurements return 50-50 and 0-100 results. This produces the desired 75% of the final measurement results in the `1` state.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/977f9510-fc86-4454-8038-c841062eff5b)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.A: Measure x1, Cut x2","tag":"quant7","version":"v1.1.1","tiles":[4,62,76,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,84,4,5,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,43,69,1,-1,-1,-1,-1,-1,-1,-1,1,3,5,-1,-1,-1,4,2,2,60,6,3,2,2,2,2,2,2,2,78,-1,3,70,2,64,6,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,68,2,64,5,-1,-1,23,40,84,-1,-1,-1,-1,-1,-1,-1,-1,4,6,-1,-1,-1,3,2,2,2,62,2,2,2,2,2,2,2,2,79,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77],"gates":[[0,13,"qCreate","free",3,0,0,1,44],[2,6,"qControl","free",0,0,0,0,-1],[1,0,"rotate","free",0,1.570796326795,0,0,-1],[2,0,"qCreate","free",2,0,0,3,44],[2,7,"qFlip","free",0,0.785398163397,0,0,-1],[2,7,"qFlip","free",0,0.785398163397,1,0,-1],[4,6,"qCombine","free",0,0,0,1,-1],[4,7,"qCombine","free",0,0,0,1,-1],[18,5,"qCompare","free",0,0,0,2,-1],[18,8,"qCompare","free",1,0,0,4,-1],[18,0,"qCreate","free",1,0,0,2,44],[18,13,"qCreate","free",3,0,0,2,44],[8,5,"measure","free",0,0,0,0,-1],[8,4,"switch","free",3,1,0,1,-1],[9,4,"qFlip","free",1,0.785398163397,0,1,-1],[9,4,"qFlip","free",1,1.570796326795,1,0,-1],[8,3,"trash","free",0,0.785398163397,0,0,-1],[9,7,"switch","free",0,1,0,1,-1],[9,8,"rotate","free",0,0,0,0,-1],[9,8,"rotate","free",0,4.712388980385,1,0,-1],[10,7,"trash","free",0,0.785398163397,0,0,-1]]}
```
