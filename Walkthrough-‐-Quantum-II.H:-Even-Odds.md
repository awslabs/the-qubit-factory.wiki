### Learning Objectives
* The player is challenged to distinguish between entangled states with an even (↑↑ + ↓↓) or odd (↑↑ - ↓↓) superposition.
* This level demonstrates the importance of relative phase between different terms in a superposition; though both the even and the odd states have the same expected values when measured on the Z-axis they produce vastly different results when measured on the X-axis.

### Solution
1. Both qubits from each entangled pair are measured on the X-axis and the results are compared.
2. Even superpositions are likely to produce matching measurements, while odd superpositions are likely to produce differing measurements.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/0ce82736-8019-4659-92c4-6ae391ef83fa)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QII.H: Even Odds","tag":"quantChallengeD","version":"v1.1.1","tiles":[-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,22,22,22,22,22,22,22,91,-1,-1,-1,-1,-1,-1,-1,-1,-1,84,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,43,53,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,84,-1,-1,-1,21,21,-1,-1,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,61,22,22,22,26,23,22,22,61,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,54,85,70,2,2,6,-1,-1,-1,-1,-1,-1,-1,3,2,2,68,76,-1],"gates":[[17,13,"qCreate","free",2,0,0,0,196],[2,13,"qControl","free",0,0,0,2,-2],[16,13,"qFlip","free",0,1.570796326795,0,0,-2],[1,13,"upgrade","free",0,0.392699081699,0,2,-1],[0,13,"cCreate","free",0,0,0,1,196],[18,0,"cCreate","free",1,0,0,2,196],[18,5,"compare","free",0,0.785398163397,0,2,-1],[5,10,"measure","free",1,1.570796326795,0,0,-1],[13,10,"measure","free",1,1.570796326795,0,0,-1],[13,9,"trash","free",0,0.785398163397,0,0,-1],[5,9,"trash","free",0,0.785398163397,0,0,-1],[9,7,"switch","free",3,1,0,1,-1],[10,7,"cInvert","free",1,1,0,0,-1],[10,7,"cInvert","free",1,0,1,0,-1],[9,6,"trash","free",0,0.785398163397,0,0,-1]]}
```
