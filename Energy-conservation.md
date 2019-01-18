### Survey
1. radio and sensor big impact on power consumption. Computations less so. (1 bit vs 1000 instructions)
1. We will focus on software solutions
1. Complementing techniques
* duty cycling
  * Sensor based power management: go to sleep when idle and make effective use of uptime
  * topology control: use dynamic topology to exploit redundancy in the network.
* Data driven aproaches
  * Data reduction
    * data compression. cpu cheaper then radio
    * edge processing
    * Data prediction: Model building at sink. Less accurate, less communication because no real-time calls on GET
      * Stochastic model: to depect state of observed area/phenomenon to a [palpable] degree of certainty
      * Time series forecsating. Prediction based on temporally distributed data
      * Algorithmic: other model built by an algorithm
  * Data-aware sensing schemes. trading off certainty with energy consumption. Through adaptive sensor intervalles, image composition of complementary sensors based on the observations. Trades QoI for energy (qoi-energy-management)
* Mobility based: ook genoemd, maar vereist specifieke hardware (changes)

TODO: why some things server based ISO sensor based (with regard to data reduction and cheap computations)
### Challenges
* resources: energy, bandwidth, memory, processing. Energy chief concern.
* Qos moeilijk hierdoor
* Iedere node is anders door event sensing en distance to basestation

### Survey extra bron
* active cpu 10% radio ISO 0.1%
* Maar onderschrijft wel de asserties (niet expliciet de 0.1% though)