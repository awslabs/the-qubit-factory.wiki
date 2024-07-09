### Learning Objectives
* The player is challenged to transport qubits from one side of the factory to the other, under the restriction that only classical bits can be directly transmitted. 
* The source / destination share maximally entangled qubit pairs to be used as a resource.
* This level can be solved via an implementation of the quantum teleportation protocol.

### Solution
The solution follows the standard quantum teleportation protocol:
1. The data qubit is entangled with one of the qubits from the Bell pair.
2. The two qubits at the source are measured on perpendicular axis, and the measurement results are transmitted to the destination.
3. The second qubit from the Bell pair is flipped on the `X` and `Z` axis conditional on the transmitted measurement results.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/354a1ef0-c579-400b-b4a5-f5ec84f7b0f9)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"H.B: Beam me up","tag":"teleport","version":"v1.1.2","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,24,22,22,40,84,-1,-1,1,3,2,2,2,70,2,2,60,84,-1,-1,21,84,4,68,2,2,2,78,-1,-1,-1,4,68,60,84,23,22,44,22,26,43,69,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,23,22,22,22,44,22,22,26,1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,-1,3,2,5,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,74,70,2,2,6,-1,-1,-1,-1,-1,-1,-1,3,2,2,68,76,-1],"gates":[[9,7,"cCombine","free",0,0,0,1,-2],[9,6,"cCombine","free",0,0,0,1,-2],[0,0,"qCreate","free",1,0,0,1,95],[18,0,"qCreate","free",1,0,0,2,95],[18,5,"qCompare","free",0,1.963495408494,0,2,-2],[1,13,"qCreate","free",0,3,0,0,-1],[17,13,"qCreate","free",2,0,0,0,-1],[2,13,"qControl","free",0,0,0,2,-2],[16,13,"qFlip","free",0,1.570796326795,0,0,-2],[4,5,"qControl","free",0,0,0,0,-2],[4,6,"qFlip","free",0,1.570796326795,0,0,-2],[4,6,"qFlip","free",0,0.785398163397,1,0,-2],[5,6,"measure","free",0,0,0,0,-2],[6,6,"trash","free",0,0,0,0,-2],[7,5,"measure","free",0,1.570796326795,0,0,-2],[8,5,"trash","free",0,0,0,0,-2],[12,5,"trash","free",0,0,0,0,-2],[15,4,"trash","free",0,0,0,0,-2],[12,6,"switch","free",3,1,0,1,-1],[13,6,"qFlip","free",1,0.785398163397,0,1,-1],[13,6,"qFlip","free",1,1.570796326795,1,0,-1],[14,5,"qFlip","free",0,0,0,1,-1],[14,4,"switch","free",0,1,0,1,-1],[14,5,"qFlip","free",0,0,1,0,-1]]}
```
