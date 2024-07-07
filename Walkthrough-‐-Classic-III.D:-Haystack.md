### Learning Objectives
* The player is challenged to identify a particular sequence within a string on bits, requiring sophisticated logical reasoning and use of control gates.

### Solution
1. A series of three identical devices is enacted on the main line. Each device outputs a `0` unless the preceding bit that entered was a `1`.
2. A `1` bit is output from the third device if and only if at least four sequential bits were in the `1` state. In this case the `1` bit is sent to the output.
3. The solution also includes a counter, which outputs a `0` bit once ten bits have passed through.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/86a0aec8-270d-4d25-9e1c-0b5f06346ef9)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CIII.D: Haystack","tag":"classPuzzle9","version":"v1.1.1","tiles":[24,22,22,22,22,22,30,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,24,52,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,90,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,22,52,25,21,21,-1,90,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,84,46,25,-1,21,21,21,54,44,22,22,22,22,22,22,22,22,22,22,80,42,26,-1,21,21,23,22,22,48,52,22,22,48,52,22,22,48,52,82,22,25,84,44,91,-1,-1,-1,44,42,84,-1,44,42,84,-1,44,42,84,-1,43,47,26,-1,-1,-1,-1,57,-1,-1,-1,57,-1,-1,-1,57,-1,-1,-1,23,26,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[4,6,"switch","free",2,0,0,1,-1],[4,5,"cInvert","free",0,0,0,1,-1],[4,5,"cInvert","free",0,1,1,1,-1],[8,6,"switch","free",2,0,0,1,-1],[8,5,"cInvert","free",0,0,0,1,-1],[8,5,"cInvert","free",0,1,1,1,-1],[12,5,"cInvert","free",0,0,0,1,-1],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,0,"cCreate","free",1,0,0,0,0],[17,5,"cCombine","free",0,0,0,0,-1],[3,5,"cSplit","free",0,0,0,0,-1],[5,6,"trash","free",0,0.785398163397,0,0,-1],[3,6,"cCombine","free",0,0,0,0,-1],[3,7,"cCreate","free",3,0,0,0,1],[7,5,"cSplit","free",0,0,0,0,-1],[12,6,"switch","free",2,0,0,1,-1],[12,5,"cInvert","free",0,1,1,1,-1],[11,5,"cSplit","free",0,0,0,0,-1],[13,6,"trash","free",0,0.785398163397,0,0,-1],[11,6,"cCombine","free",0,0,0,0,-1],[7,6,"cCombine","free",0,0,0,0,-1],[7,7,"cCreate","free",3,0,0,0,1],[11,7,"cCreate","free",3,0,0,0,1],[9,6,"trash","free",0,0.785398163397,0,0,-1],[15,6,"switch","free",3,0,0,1,-1],[16,6,"cCombine","free",3,0,0,0,-1],[16,6,"cCombine","free",0,0,1,0,-1],[16,5,"trash","free",0,0.785398163397,0,0,-1],[1,4,"cCreate","free",0,0,0,0,9],[2,4,"cCombine","free",0,0,0,0,-1],[13,4,"sync","free",0,0.785398163397,0,0,-1],[13,5,"sync","free",2,0,0,0,-2],[3,1,"cInvert","free",0,0,0,0,-1],[4,1,"cCreate","free",2,0,0,0,-1],[2,3,"delay","free",1,0,0,7,-1],[2,2,"delay","free",1,0,0,7,-1],[14,4,"switch","free",2,0,0,1,-1],[14,3,"cCombine","free",2,0,0,0,-1],[14,3,"cCombine","free",3,0,1,0,-1],[13,3,"trash","free",0,0.785398163397,0,0,-1],[16,2,"cInvert","free",0,0,0,1,-1]]}
```



 