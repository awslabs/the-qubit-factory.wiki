### Learning Objectives
* The level challenges players to determine whether two strings of bits are the same for every entry.
* Solutions require the player to construct a circuit that would be equivalent to a `FOR` or a `WHILE` loop in higher-level languages.

### Solution
1. The main part of the solution consists of a bit-wise comparison between the two strings, which immediately sends a signal `0` to the output if a discrepancy is detected.
2. The secondary part of the solution consists of counter which sends a signal `1` to the output after all 8 bits have passed through.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/33de8fc2-b4bd-4298-b2e0-3a031e113f11)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CIII.A: Strict Equality","tag":"classPuzzle8","version":"v1.1.1","tiles":[24,22,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,24,25,-1,-1,-1,-1,-1,-1,-1,21,23,22,22,22,22,40,84,-1,-1,43,45,22,22,22,52,22,44,22,91,-1,24,22,22,22,52,22,22,80,26,84,-1,-1,24,22,22,26,-1,-1,-1,21,24,44,22,22,22,22,82,22,22,25,84,23,22,22,22,25,-1,24,26,21,21,-1,-1,-1,-1,-1,-1,-1,43,47,22,22,22,22,26,-1,21,-1,57,90,-1,-1,-1,-1,-1,-1,-1,23,26,-1,-1,-1,-1,-1,-1,21,-1,-1,90,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,53,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,0,"cCreate","free",1,0,0,0,0],[2,0,"cCreate","free",2,0,0,0,0],[2,13,"cCreate","free",2,0,0,0,0],[5,5,"switch","free",0,1,0,1,-1],[5,6,"cInvert","free",0,1,0,0,-1],[5,6,"cInvert","free",0,0,1,0,-1],[6,5,"trash","free",0,0.785398163397,0,0,-1],[9,5,"switch","free",3,0,0,1,-1],[10,5,"cCombine","free",1,0,0,0,-1],[10,5,"cCombine","free",0,0,1,0,-1],[10,6,"trash","free",0,0.785398163397,0,0,-1],[8,6,"sync","free",0,0.785398163397,0,0,-1],[8,7,"sync","free",2,0,0,0,-2],[2,9,"cCreate","free",3,0,0,0,7],[3,12,"cCreate","free",3,0,0,0,1],[3,7,"cCombine","free",0,0,0,0,-1],[3,11,"cInvert","free",1,0,0,0,-1],[3,9,"delay","free",1,0,0,7,-1],[3,10,"delay","free",1,0,0,7,-1],[11,8,"switch","free",3,0,0,1,-1],[16,5,"cCombine","free",0,0,0,0,-1],[12,8,"cCombine","free",3,0,0,0,-1],[12,8,"cCombine","free",0,0,1,0,-1],[12,7,"trash","free",0,0.785398163397,0,0,-1],[14,5,"cInvert","free",0,0,0,0,-1]]}
```



 