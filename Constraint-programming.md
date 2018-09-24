## TODO
* papers
* Benchmark
## Technical Debt
* niet changen als heuristics hetzelfde zijn
## Papers
### General
* [efficient] Solvers can be designed specifically for models
* local inconsistency cannot statisfy general consistency
* (refine/)pruning (local consistency)
* Backtracking
    * Optimal (systematic)
* Todo: research constraint propagation
* Todo: research variable prioritization (automated)
    * Example fill reachable value next
    * variable priopr: do-able
    * value prior: niet nuttig (oplossing moet optimaal zijn)
#### Thoughts
* arc inconsistency
### Feature model
* paramter: any characteristic of a [feature] that can be measured
  * basic parameters
  * derived parameters
### Transformation
* OCL: Object Constraint Language.
* **ECL**i**PS**e solver
### Tool composition
* USE: UML specifiation Environment (UML+OCL declaration)
* Exists of:
  * .use
  * .invs: invariants
  * .assl: procedures that formulate snapshot
  * .cmd: used to run commands such as test cases
* USE and ASSL are lightweight (no ref!)
* ASSL:try(Sequence{v1,v2,v3}). Generates sequence of configurations
  * Possibly difficult for optimization

## Problems
* Problems with continous domain
* Problems with loose coupling
* Problems with changing values

## Possible implementation
* Choco solver (Java)
* calculations as CArExpression.
* RPM parameters as constants (obligatory)
* Needs bindings between RPM vars!
  * Encode model name as int
  * Constraints to enforce

## TODO
* contemplate running constraint filtering before execution (in root node)

## Benchmarking
* TODO formally calculate
### Large model
* setup:
* 5 ModelComponents
* 5 RPM's each
* = 3125 configurations (%d valid %d invalid)
* Brute force: ~10 minutes (578 seconds)
* Constraint: +1 minute (71.6 seconds)
* improvement factor ~8

### Worst case model
* Setup: same as _Large Model_
* All valid
* Brute force: 7.7 minutes (465 seconds)
* Constraint: 2.7 minutes (160 seconds)
* improvement factor ~3

### Simple model, first step invalid
* Setup:
    * 2 ModelComponents
    * 2 RPM's each
    * 4 configurations (2 valid, 2 invalid)
* Brute force: .566 seconds
* constraint: .350 seconds
* imporovement factor 1.6

### Simple model, second step invalid
* Setup: same as _Simple model_, but second ModelComponent contains 1 invalid RPM
* Brute force: .378
* Constraint: .325
* Improvement factor: very small 1.16

### Simple all valid test
* Setup: same as _Simple model_, but all 4 configurations valid
* Brute force: .373
* Constraint: .321
* Improvement factor: very small 1.16

### Trivial model (Full model)
* Setup:
    * 1 component
    * 3 RPM's (2 valid, 1 invalid)
* Brute force: .48
* Constraint: .xx
* Improvement factor: very small, but negative (0.9)
