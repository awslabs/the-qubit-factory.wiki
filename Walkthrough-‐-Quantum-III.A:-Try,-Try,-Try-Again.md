### Learning Objectives
* By this point players should have an understanding that measurements of quantum systems are active; they change the state of the system. 
* This level demonstrates that through proper choice of measurements it may be possible to alter a quantum system in a desirable way (similar to measurement-based quantum computing).

### Solution
1. A sequence of measurement components are placed with the axis of measurement shifting (+π/8) between each component. Each measurement has a high probability of producing the same result as the preceding measurement (given that the change in measurement axis is small), thus the sequence of measurements will likely flip each spin.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/74dece73-ead6-4b1c-b725-4440f2a64f0b)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QIII.A: Try,Try,Try Again","tag":"quantChallengeA","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,2,60,60,60,60,60,60,60,60,2,2,2,2,78,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[0,0,"qCreate","free",1,0,0,1,94],[18,0,"qCreate","free",1,1,0,2,94],[18,5,"qCompare","free",0,4.712388980385,0,2,-1],[6,5,"measure","free",0,5.105088062083,0,0,-1],[7,5,"measure","free",0,5.497787143782,0,0,-1],[8,5,"measure","free",0,5.890486225481,0,0,-1],[9,5,"measure","free",0,0,0,0,-1],[10,5,"measure","free",0,0.392699081699,0,0,-1],[12,5,"measure","free",0,1.178097245096,0,0,-1],[11,5,"measure","free",0,0.785398163397,0,0,-1],[13,5,"measure","free",0,1.570796326795,0,0,-1]]}
```
