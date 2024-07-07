### Learning Objectives
* The player must understand representations of qubits as a superposition in a chosen basis in order to transform a set of input qubits to match the output qubits shown.
* Ordinarily an appropriate transform could be determined through visual inspection. However, in this level the input qubits are given as superpositions in either the `Z` or the `X` basis rather than as points on the Bloch sphere, so players must re-adjust the qubits bases in order to easily determine the appropriate transformation.

### Solution
1. The measurement component on the top rail is set (slightly) closer to anti-alignment with the input qubits. This setting increases the odds of returning a `1` measurement to 69% as desired.
2. On the bottom rail, the first measurement is set to return a 50-50 result. The second two measurements return 50-50 and 0-100 results. This produces the desired 75% of the final measurement results in the `1` state.  

![image](https://github.com/awslabs/the-qubit-factory/assets/141962782/57cdf83d-aaad-405e-a5ea-e2b87f676b27)

Level File (copy then paste into Qubit Factory)
```javascript
{"name":"QI.H: Superposition","tag":"quant6B","version":"v1.1.1","tiles":[4,68,76,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,74,5,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,2,2,2,2,2,2,2,2,62,2,2,2,2,2,2,2,2,78,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,4,2,2,2,2,2,2,2,2,68,2,2,2,2,2,2,2,2,79,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,1,3,68,76,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,74,6],"gates":[[18,5,"qCompare","free",0,4.319689898686,0,2,-1],[18,8,"qCompare","free",1,0.392699081699,0,4,-1],[1,0,"qFlip","free",0,0,0,3,-1],[1,13,"qFlip","free",0,1.570796326795,0,3,-1],[2,0,"qCreate","free",2,2,0,1,94],[2,13,"qCreate","free",2,3,0,1,94],[17,0,"qCreate","free",0,0,0,2,94],[17,13,"qCreate","free",0,1,0,2,94],[9,8,"qFlip","free",0,0,0,0,-1],[9,5,"rotate","free",0,4.319689898686,0,0,-1]]}
```
