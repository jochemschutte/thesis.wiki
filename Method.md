
## DSM
### Design cycle
* "Treatment is the interaction between artefact and problem context"
### Validation & Evaluation
* Validation
  * Before implementation
  * Quote: Frequently used research methods are modeling, simulation, and testing, methods that are called “single-case mechanism experiments”
* Evaluation
  * After implementation
  * Frequently used research methods are statistical surveys and observational case studies (Chap. 17), but experimental research can be used too.
### Research methods 
#### validation
* Single-case mechanism experiments (with validation model)
* Technical action research
  * prototype against real-world (no simulation!)
  * final stage to scale from lab to real-world
#### problem & implementation evaluation
* Surveys
* (Observational) case study
* Single-case  mechanism experiments (experiments for short)

## Simulation
* (Analogic) model of the intended context
  * Represents targets (sensors)
* TODO verify simulation conditions and case

## Iterations
#### 1. RUM
1. metamodel
2. test case implementation
    * Defend validity and representative
3. Runnable metamodel
4. RUM metamodel improvements & test adaptations
  * Could model, could not run
    * calculation ordering
    * non-consuming consumers (CALC)
    * Specifiable requirements. Introduces a new specifiable componenet, reduces nr of components. No componenets just for requirement
5. constraint programming algorithm
    * Validation: Do mapping on {M, C, D(, O)}
    * Evaluation: benchmark
#### 2. Components (simulated & distribution mocked on single machine)
1. metamodel(simulated)
2. Simulator & test case implementation
    * Pubsub simulated, RDD simulated, not distributed
    * Defend validity and representative
    * Function over performance testing. implementation and simulator not run as scaleable
3. metamodel improvements & simulator adaptations
* noted improvements 1&3
  * ability to map/filter data according to key (mitigate participation bias)
  * adjustments and shortcuts to facilitate high intensity runs (large nr processors and/or high speedup)



