### Learning Objectives
* The player is challenged to transform a given entangled state on three qubits into a maximally entangled state (Bell pair) on two qubits. To do so players must properly understand the _wavefunction collapse_ when a single qubit from an entangled state is measured.
* This level serves as an introduction to entanglement distillation, which is employed in several later levels.

### Solution
1. The bottom qubit is measured in the `Z` basis.
2. If the measurement result was a `0` then the remaining two qubits are kept (as it is known that they are in a maximally entangled state), else they are incinerated.
3. A final flip gate is applied to transform the entangled state into a Bell pair.

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/af61a6b2-d46a-4e78-b09f-75c20089a0ed)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QIII.D: Distillary","tag":"simpleDistill","version":"v1.1.1","tiles":[-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,75,75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,2,95,-1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,73,63,1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,73,63,-1,-1,4,2,2,2,2,5,1,-1,4,2,2,2,95,-1,73,63,3,64,2,6,-1,-1,84,-1,1,69,-1,1,-1,-1,-1,-1,-1,1,3,2,64,2,2,2,2,67,5,3,64,84,1,-1,-1,-1,-1,-1,3,2,2,64,2,60,84,24,42,12,22,42,26,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,23,22,26,-1,3,2,2,2,6,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],"gates":[[18,5,"qDubCompare","free",0,0,0,0,-1],[18,8,"qDubCompare","free",0,0,0,0,-1],[1,7,"qControl","free",3,1.570796326795,0,0,-1],[4,9,"qCombine","free",0,0,0,1,-1],[4,10,"qCombine","free",0,0,0,1,-1],[4,11,"qCombine","free",0,0,0,1,-1],[2,8,"qControl","free",3,0,0,0,-1],[3,8,"rotate","free",1,4.712388980385,0,0,-1],[3,8,"rotate","free",1,0.785398163397,1,0,-1],[1,9,"qControl","free",3,1.570796326795,0,0,-1],[2,7,"rotate","free",1,3.14159265359,0,0,-1],[2,7,"rotate","free",1,0.785398163397,1,0,-1],[2,9,"rotate","free",1,1.570796326795,0,0,-1],[2,9,"rotate","free",1,0.785398163397,1,0,-1],[3,2,"qCreate","free",1,0,0,5,-1],[2,2,"qCreate","free",1,0,0,5,-1],[1,2,"qCreate","free",1,0,0,5,-1],[6,11,"measure","free",0,0,0,0,-1],[7,11,"trash","free",0,0.785398163397,0,0,-1],[9,11,"switch","free",2,1,0,1,-1],[9,10,"qCombine","free",0,0,0,0,-1],[9,10,"qCombine","free",3,0,1,0,-1],[9,9,"trash","free",0,0.785398163397,0,0,-1],[12,11,"switch","free",2,1,0,1,-1],[12,10,"qCombine","free",3,0,0,0,-1],[12,10,"qCombine","free",0,0,1,0,-1],[13,10,"trash","free",0,0.785398163397,0,0,-1],[12,9,"qFlip","free",1,0.785398163397,0,0,-1]]}
```
