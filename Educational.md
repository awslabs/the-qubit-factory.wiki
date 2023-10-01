## Correspondence to known Algorithms

Several of the challenges in _The Qubit Factory_ directly correspond to well-known algorithms and protocols, including:
* Superdense Coding: **H.A+**
* Quantum Teleportation: **H.B**
* Entanglement Distillation: **H.B+**
* Error Correction (Classical/Quantum): **CII.E, H.C+**
* Bernstein–Vazirani algorithm: **CII.G, H.D+**
* Quantum Repeaters: **QIII.C**
* CHSH Game: **QIII.F**

It follows that _The Qubit Factory_  could be a useful tool for physics students studying these algorithms as:
1.  users can view the action of algorithm step-by-step and examine intermediate states that arise.
2.  users can experiment with seeing how the outcome differs with changes to the setup, as well as explore different variations of an algorithm.






Quantum State Tomography (Single Qubit): QI.D, QII.B, QIII.E
Quantum State Tomography (Qubit Pair): QIII.G, H.E, H.E+
Quantum State Tomography (GHZ State): H.F, H.F+

Reversibility/Unitary of Quantum Computation: QI.A, QII.C, QII.D, QII.F

```javascript
{"name":"H.A+: Super-dense!","tag":"dense","version":"v0.5.7","tiles":[55,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,55,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,21,23,22,22,22,22,22,22,40,84,-1,-1,-1,-1,-1,24,22,22,22,91,-1,-1,-1,-1,-1,-1,4,68,2,64,2,2,70,2,60,84,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,4,68,2,60,84,-1,-1,-1,24,22,22,22,40,84,1,-1,-1,-1,-1,3,2,5,23,22,22,22,94,21,-1,-1,4,68,2,6,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,21,-1,-1,3,2,5,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,21,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,21,57,74,70,2,2,6,-1,-1,-1,-1,-1,-1,-1,3,2,2,68,76,57],"gates":[[1,13,"qCreate","free",0,3,0,0,-1],[17,13,"qCreate","free",2,0,0,0,-1],[2,13,"qControl","free",0,0,0,2,-2],[16,13,"qFlip","free",0,1.570796326795,0,0,-2],[0,0,"cCreate","free",1,0,0,1,94],[0,13,"cCreate","free",3,1,0,1,94],[9,6,"qCombine","free",0,0,0,2,100],[12,6,"qControl","free",0,0,0,0,-1],[12,7,"qFlip","free",0,1.570796326795,0,0,-1],[12,7,"qFlip","free",0,0.785398163397,1,0,-1],[14,7,"measure","free",0,0,0,0,-1],[14,6,"measure","free",0,1.570796326795,0,0,-1],[18,5,"compare","free",0,0.785398163397,0,2,-1],[18,8,"compare","free",3,0.785398163397,0,4,-1],[18,0,"cCreate","free",1,0,0,2,94],[18,13,"cCreate","free",3,1,0,2,94],[15,7,"trash","free",0,0.785398163397,0,0,-1],[15,6,"trash","free",0,0.785398163397,0,0,-1],[5,8,"trash","free",0,0.785398163397,0,0,-1],[8,5,"trash","free",0,0.785398163397,0,0,-1],[4,8,"switch","free",0,1,0,1,-1],[7,5,"switch","free",0,1,0,1,-1],[4,9,"qFlip","free",0,0.785398163397,0,1,-1],[4,9,"qFlip","free",0,1.570796326795,1,0,-1],[7,6,"qFlip","free",0,0.785398163397,0,1,-1],[7,6,"qFlip","free",0,0,1,0,-1]]}
```
