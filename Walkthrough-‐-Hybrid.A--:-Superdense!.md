### Learning Objectives
* The player is challenged to transmit two bits of data from source to destination while sending only a single physical qubit. The source / destination share entangled qubits (Bell pairs).
* This level demonstrates that shared entanglement can be utilized to achieve something that would otherwise not be possible (in this case the reliable encoding of two bits within a single qubit).

### Solution
The solution follows a standard implementation of superdense coding:
1. `X` and `Z` flips are applied to the source half of the Bell pair (conditional on the two bits that one would like to encode), and the qubit is sent to the destination.
2. The sent qubit is disentangled with the destination half of the Bell pair. These two qubits are then measured to retrieve the two bits of encoded data.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/a23f333b-ed21-4f9f-8b39-f279b50bd84a)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"H.A+: Super-dense!","tag":"dense","version":"v1.1.2","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,23,22,22,22,22,22,22,40,84,-1,-1,-1,-1,-1,24,22,22,22,91,-1,-1,-1,-1,-1,-1,4,68,2,64,2,2,70,2,60,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,4,68,2,60,84,-1,-1,-1,24,22,22,22,40,84,1,-1,-1,-1,-1,3,2,5,23,22,22,22,94,21,-1,-1,4,68,2,6,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,21,-1,-1,3,2,5,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,57,74,70,2,2,6,-1,-1,-1,-1,-1,-1,-1,3,2,2,68,76,57],"gates":[[1,13,"qCreate","free",0,3,0,0,-1],[17,13,"qCreate","free",2,0,0,0,-1],[2,13,"qControl","free",0,0,0,2,-2],[16,13,"qFlip","free",0,1.570796326795,0,0,-2],[0,0,"cCreate","free",1,0,0,1,94],[0,13,"cCreate","free",3,1,0,1,94],[9,6,"qCombine","free",0,0,0,2,100],[12,6,"qControl","free",0,0,0,0,-1],[12,7,"qFlip","free",0,1.570796326795,0,0,-1],[12,7,"qFlip","free",0,0.785398163397,1,0,-1],[14,7,"measure","free",0,0,0,0,-1],[14,6,"measure","free",0,1.570796326795,0,0,-1],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[18,0,"cCreate","free",1,0,0,2,94],[18,13,"cCreate","free",3,1,0,2,94],[15,7,"trash","free",0,0.785398163397,0,0,-1],[15,6,"trash","free",0,0.785398163397,0,0,-1],[5,8,"trash","free",0,0.785398163397,0,0,-1],[8,5,"trash","free",0,0.785398163397,0,0,-1],[4,8,"switch","free",0,1,0,1,-1],[7,5,"switch","free",0,1,0,1,-1],[4,9,"qFlip","free",0,0.785398163397,0,1,-1],[4,9,"qFlip","free",0,1.570796326795,1,0,-1],[7,6,"qFlip","free",0,0.785398163397,0,1,-1],[7,6,"qFlip","free",0,0,1,0,-1]]}
```
