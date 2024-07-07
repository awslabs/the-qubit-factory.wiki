### Learning Objectives
* This level requires players to form a full adder to compute the sum of two 64-bit numbers.

### Solution
This solution follows a straight-forward implementation of a full adder.
1. The lower components compute and output the binary sum of three bits (i.e. the two inputs and the carry).
2. The upper components compute the carry bit and loop it around to the next cycle. 

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/c546ea82-ef94-4dbf-8bbf-76f4d3580fa1)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.A: Inversion","tag":"quant1","version":"v1.1.1","tiles":[75,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,75,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,62,68,62,2,62,68,62,2,2,2,2,2,2,2,2,78,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,62,68,62,2,68,62,68,2,2,2,2,2,2,2,2,79,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,77,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,77],"gates":[[0,0,"qCreate","free",1,0,0,1,44],[18,0,"qCreate","free",1,0,0,2,44],[0,13,"qCreate","free",3,1,0,1,44],[18,13,"qCreate","free",3,1,0,2,44],[18,5,"qCompare","free",0,1.178097245096,0,2,-1],[18,8,"qCompare","free",1,5.105088062083,0,4,-1],[3,8,"qFlip","free",0,5.497787143782,0,0,-1],[4,8,"rotate","free",0,3.926990816987,0,0,-1],[5,8,"qFlip","free",0,4.71238898038,0,0,-1],[3,5,"rotate","free",0,1.570796326795,0,0,-1],[5,5,"rotate","free",0,5.497787143782,0,0,-1],[4,5,"qFlip","free",0,1.570796326795,0,0,-1],[7,5,"rotate","free",0,0.785398163397,0,0,-1],[9,5,"rotate","free",0,4.712388980385,0,0,-1],[8,8,"rotate","free",0,2.356194490192,0,0,-1],[8,5,"qFlip","free",0,1.570796326795,0,0,-1],[7,8,"qFlip","free",0,4.712388980385,0,0,-1],[9,8,"qFlip","free",0,5.497787143782,0,0,-1]]}
```



 