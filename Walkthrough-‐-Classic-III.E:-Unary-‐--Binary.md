### Learning Objectives
* The player is challenged to identify a particular sequence within a string of bits, requiring sophisticated logical reasoning and use of control gates.

### Solution
1. A series of three identical devices is enacted on the main line. Each device outputs a `0` unless the preceding bit that entered was a `1`.
2. A `1` bit is output from the third device if and only if at least four sequential bits were in the `1` state. In this case the `1` bit is sent to the output.
3. The solution also includes a counter, which outputs a `0` bit once ten bits have passed through.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/0bc0d626-241c-40d9-86bd-1047852819d1)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CIII.E: Unary <<< Binary","tag":"binaryencode","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,54,44,22,25,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,23,40,46,52,56,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,24,52,52,52,22,46,56,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,21,-1,24,22,52,26,-1,-1,-1,-1,21,23,22,48,44,48,44,22,25,23,80,31,40,42,84,-1,-1,24,22,91,-1,-1,23,26,23,26,-1,21,24,82,48,52,45,56,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,43,47,22,22,22,26,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,84,23,22,22,22,22,22,22,22,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[2,5,"cSplit","free",0,0,0,0,-1],[3,5,"cCombine","free",0,0,0,0,-1],[4,5,"cSplit","free",0,0,0,0,-1],[5,5,"cCombine","free",0,0,0,0,-1],[18,5,"compare","free",0,0.785398163397,0,2,-1],[0,0,"cCreate","free",1,0,0,1,20],[18,0,"cCreate","free",1,1,0,2,-1],[8,1,"cCreate","free",0,0,0,0,3],[9,1,"cCombine","free",0,0,0,0,-1],[10,2,"switch","free",0,1,0,1,-1],[11,2,"cCombine","free",2,0,0,0,-1],[12,2,"cInvert","free",0,0,0,0,-1],[13,2,"cCreate","free",2,0,0,0,1],[9,3,"cInvert","free",0,0,0,0,-1],[10,3,"cInvert","free",0,1,0,1,-1],[10,3,"cInvert","free",0,0,1,1,-1],[11,3,"cInvert","free",0,0,0,0,-1],[13,3,"cCombine","free",2,0,0,0,-1],[14,3,"cCreate","free",2,0,0,0,1],[12,4,"cInvert","free",0,0,0,1,-1],[12,4,"cInvert","free",0,1,1,1,-1],[9,5,"sync","free",0,0.785398163397,0,0,-1],[11,5,"switch","free",0,1,0,1,-1],[12,5,"switch","free",2,0,0,1,-1],[13,5,"trash","free",0,0.785398163397,0,0,-1],[9,6,"sync","free",2,0,0,0,-2],[10,6,"cSplit","free",0,0,0,0,-1],[11,6,"cInvert","free",0,1,0,0,-1],[11,6,"cInvert","free",0,0,1,0,-1],[12,6,"cCombine","free",1,0,0,0,-1],[13,6,"cCreate","free",2,0,0,0,4],[7,7,"switch","free",3,1,0,1,-1],[8,7,"cCombine","free",1,0,0,0,-1],[8,7,"cCombine","free",3,0,1,0,-1],[7,8,"trash","free",0,0.785398163397,0,0,-1]]}
```



 