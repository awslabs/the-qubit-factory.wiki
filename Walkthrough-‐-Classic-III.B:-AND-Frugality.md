### Learning Objectives
* The player is challenged construct a logical `AND` without the use of re-zero gates.
* This level touches on the topic of universality in logic gates; many of the components in _The Qubit Factory_ are not strictly necessary as an equivalent result could be produced using combinations of other components. 

### Solution
1. Bits from input `B` are split into two different channels, via a control with a combiner gate, depending on the bits from input `A`.
2. Bits in the upper channel are set to `0` via a creation gate.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/529d92d1-36ff-43cd-b6bd-764a3d80163f)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CIII.B: AND Frugality","tag":"classPuzzle3","version":"v1.1.1","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,22,22,40,84,-1,-1,54,80,22,22,22,25,-1,-1,-1,-1,91,-1,24,22,22,44,22,22,22,22,82,84,-1,-1,21,-1,-1,-1,-1,-1,-1,21,-1,-1,21,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,-1,-1,-1,-1,24,26,-1,-1,23,22,22,22,22,22,22,22,22,44,22,22,22,22,94,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,57,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,57],"gates":[[0,0,"cCreate","free",1,0,0,1,94],[0,13,"cCreate","free",3,1,0,1,94],[18,8,"compare","free",3,0.785398163397,0,4,-1],[18,0,"cCreate","free",1,2,0,2,94],[18,13,"cCreate","free",3,3,0,2,94],[4,5,"switch","free",0,0,0,1,-1],[4,6,"cCombine","free",0,0,0,0,-1],[4,6,"cCombine","free",1,0,1,0,-1],[5,5,"trash","free",0,0.785398163397,0,0,-1],[8,5,"cCreate","free",0,0,0,0,-1],[9,5,"sync","free",0,0.785398163397,0,0,-1],[9,6,"sync","free",2,0,0,0,-2],[10,6,"trash","free",0,0.785398163397,0,0,-1],[13,8,"cCombine","free",0,0,0,0,-1]]}
```



 