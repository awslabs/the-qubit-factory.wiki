### Learning Objectives
* This level requires players to form a full adder to compute the sum of two 64-bit numbers.

### Solution
This solution follows a straight-forward implementation of a full adder.
1. The lower components compute and output the binary sum of three bits (i.e. the two inputs and the carry).
2. The upper components compute the carry bit and loop it around to the next cycle. 

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/1f892472-842e-470a-92cb-cc8294677a5a)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CIII.F: Calculon","tag":"adder","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,24,22,22,22,22,22,46,22,25,-1,-1,-1,-1,-1,-1,21,21,-1,-1,21,-1,-1,-1,-1,-1,21,84,21,-1,-1,-1,-1,-1,-1,21,21,-1,-1,21,-1,-1,-1,-1,84,46,41,21,-1,-1,-1,-1,-1,-1,21,21,-1,-1,21,-1,-1,24,22,40,26,43,47,84,-1,-1,-1,-1,-1,21,23,25,54,44,22,22,31,40,52,22,26,21,-1,-1,-1,-1,-1,24,91,-1,23,22,22,22,22,48,52,52,22,22,31,22,22,22,22,22,26,-1,-1,24,22,22,22,22,22,22,42,22,22,26,-1,-1,-1,-1,-1,-1,-1,24,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[18,5,"compare","transform",0,0.785398163397,0,2,-1],[18,0,"cCreate","free",1,2,0,2,58],[0,0,"cCreate","free",1,0,0,1,58],[0,13,"cCreate","free",3,1,0,1,58],[7,5,"switch","free",0,1,0,1,-1],[7,6,"cInvert","free",0,1,0,0,-1],[7,6,"cInvert","free",0,0,1,0,-1],[8,6,"cInvert","free",0,1,0,0,-1],[8,6,"cInvert","free",0,0,1,0,-1],[8,7,"switch","free",2,1,0,1,-1],[6,6,"cSplit","free",0,0,0,0,-1],[8,4,"switch","free",0,1,0,1,-1],[8,5,"cInvert","free",0,1,0,0,-1],[8,5,"cInvert","free",0,0,1,0,-1],[10,4,"switch","free",3,1,0,1,-1],[10,3,"switch","free",1,1,0,1,-1],[10,2,"trash","free",0,0.785398163397,0,0,-1],[9,1,"cCombine","free",2,0,0,0,-1],[2,5,"cCreate","free",0,0,0,0,1],[8,3,"trash","free",0,0.785398163397,0,0,-1],[12,4,"trash","free",0,0.785398163397,0,0,-1],[11,4,"cCombine","free",0,0,0,0,-1],[11,4,"cCombine","free",3,0,1,0,-1],[9,3,"cCombine","free",3,0,0,0,-1],[9,3,"cCombine","free",2,0,1,0,-1],[3,5,"cCombine","free",0,0,0,0,-1]]}
```



 