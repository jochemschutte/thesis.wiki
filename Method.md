<head>
<style>
ol ol {list-style-type: lower-alpha}
</style>
</head>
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
<style>
ol ol {list-style-type: lower-alpha}
</style>
<ol>
<li>RUM
  <ol type="a"> 
  <li>metamodel
  <li>test case implementation
    <ul><li>Defend validity and representative</ul>
  <li>RUM metamodel improvements & test adaptations
  </ol>
<li>Components (simulated & distribution mocked on single machine)
  <ol type="a">  
  <li>metamodel(simulated)
  <li>Simulator & test case implementation
    <ul>
    <li>Pubsub simulated, RDD simulated, not distributed
    <li>Defend validity and representative
    <li>Function over performance testing. implementation and simulator not run as scaleable
    </ul>
  <li>metamodel improvements & simulator adaptations
  </ol>
</ol>


