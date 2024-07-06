### Learning Objectives
* The level challenges players to determine a hidden function (represented by the _multi-control device_) through a judicious choice of inputs into the function.
* This problem is introduced to provide an example where the quantum version of a problem (introduced later) can be solved more efficiently than the equivalent classical problem (via the Bernstein–Vazirani algorithm). Technically speaking, this algorithm was designed to prove an oracle separation between complexity classes BQP and BPP.

### Solution
1. Three different sets of inputs are prepared (`[1,0,0]`, `[0,1,0]`, `[0,0,1]`) and fed into the device.
2. The target bit from each set of inputs is then sent to the output.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/4d1079bb-80f0-47e7-bc3e-ca955173ccb3)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"CII.G: Quality Control","tag":"vaziraniClassic","version":"v1.1.1","tiles":[-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,-1,24,22,22,44,22,22,22,22,22,22,25,-1,24,44,84,-1,-1,21,-1,21,24,22,44,22,22,22,25,-1,24,31,22,31,44,84,-1,-1,21,-1,21,21,24,44,25,-1,24,31,22,31,31,22,31,44,84,-1,-1,21,-1,21,21,21,-1,23,40,26,23,40,26,23,40,26,-1,-1,24,22,91,-1,21,21,21,54,44,52,22,22,52,22,22,52,44,22,22,26,-1,-1,-1,21,21,21,-1,-1,-1,24,22,22,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,23,22,22,22,46,52,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,23,22,22,22,22,22,22,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,22,22,22,22,22,46,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,52,56,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[6,5,"switch","free",0,1,0,1,-1],[9,5,"switch","free",0,1,0,1,-1],[12,5,"switch","free",0,1,0,1,-1],[12,6,"cInvert","free",0,1,0,0,-1],[12,6,"cInvert","free",0,1,1,0,-1],[9,6,"cInvert","free",0,1,0,0,-1],[9,6,"cInvert","free",0,1,1,0,-1],[6,6,"cInvert","free",0,1,0,0,-1],[6,6,"cInvert","free",0,1,1,0,-1],[4,4,"cCombine","free",0,0,0,1,-1],[4,3,"cCombine","free",0,0,0,1,-1],[4,2,"cCombine","free",0,0,0,1,-1],[14,4,"cCombine","free",0,0,0,1,-1],[14,3,"cCombine","free",0,0,0,1,-1],[14,2,"cCombine","free",0,0,0,1,-1],[18,5,"compare","free",0,0.785398163397,0,0,-1],[18,0,"cCreate","free",1,0,0,2,0],[13,6,"cCombine","free",0,0,0,1,-1],[5,6,"cCombine","free",0,0,0,1,-1],[9,8,"cCreate","free",2,0,0,0,1],[9,9,"cCreate","free",2,1,0,0,3],[9,10,"cCreate","free",2,0,0,0,2],[15,4,"trash","free",0,0.785398163397,0,0,-1],[15,3,"trash","free",0,0.785398163397,0,0,-1],[15,2,"trash","free",0,0.785398163397,0,0,-1],[4,6,"cCreate","free",0,0,0,0,3],[8,8,"cInvert","free",0,0,0,0,-1],[7,8,"cCombine","free",2,0,0,0,-1],[10,7,"cCreate","free",2,0,0,0,2],[9,11,"cInvert","free",0,0,0,0,-1],[8,10,"cCombine","free",2,0,0,0,-1],[10,11,"cCreate","free",2,0,0,0,1]]}
```



 