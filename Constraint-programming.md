## Technical Debt
* niet changen als heuristics hetzelfde zijn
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

