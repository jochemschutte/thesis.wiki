## QoI definition
* Accuracy
  * Value as close to real world value
  * Cannot be improved by platform, relies on measurement
* Precision
  * consistency of information
  * Can be improved by averaging values of same sensor
* Completeness
  * information real-estate
  * is lost through aggegation
* Timeliness
  * how fast
  * provided by throughput and scaling
* Throughput
  * how much is generated
  * factor for scaling
* Reliability
  * is information free of change?
  * Geen idee wat hiermee te doen
* Usability
  * What is the ease of use for the current state of information
  * throughout the network Usability becomes higher (completeness typically lower)
* Tunability
  * Can data be modified as end-user requirements change
  * Done by editing the topology (and recalculating old raw data)
* Affordability
  * what is the cost of calculating information
  * (supply in-memory components)
* Reusability
  * Can data be reused (replicated
  * (raw) data can be distributed along different channels for different processors, for different purposes

### QoS challenges
Main challenges:
1. Extreme resource constraints
1. Large scale and dynamic deployment
1. application-specific & data-centric communication

### qos multi-layer strategy
* classic: delay, jitter, bandwidth packet loss
* WSN specific: coverage, exposure (how well can an object be seen), energy cost, lifetime
* challenges in lifetime can be solved individually, but to expensive (strain on resources). Therefore single management solution.
