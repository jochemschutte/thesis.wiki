# Terminology
* **metadata** auxiliary data sensors sends about itself, along with application data
## Architecture
### sensor-cloud
* Cloud virtualizes physical sensors
* Flexible, rliable, schalable
* [ref] p2 Sensor modeling language [24]
### Wearable health -> cloud
* Cloud processing: storage, analytics and visualzation
* Cloud: scalable & accessible
### Cloud things: integrating iot and cloud
* sensorcloud: possible storage solution
* Storage limtations
### iot big data difficulties
* massive amounts of real-time, heterogeneous information
* problem with geographicly distributed storage and computation (map-reduce)
### storage object vs document
* data production, information management and application development decoupled
* balance cost and performance for data maintenance and analysis
* |is monitoring-oriented!|
* potential PaaS: Cloud4Sensing
* Two types of data:
  * Observations: encapsulated in a document
  * Objects
### databaess
* needs to deal with heterogeneous data
* relational db often slower
  * Hadoop
  * NoSQL
    * key-value
    * document-store
    * column-store
    * graph store


## Resource models
### Boek Aksit
* [ref] resource models p.63 ref[2,89]
  * https://s3.amazonaws.com/academia.edu.documents/41785662/camera_ready1.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1529570241&Signature=vYuid%2BxGIeqRbm8LhjO3eV06Df8%3D&response-content-disposition=inline%3B%20filename%3DModeling_resources_in_a_UML-based_simula.pdf
  * http://www.mrtc.mdh.se/publications/1741.pdf
* resource aware component: p.64-65
* Resource utilisation model (RUM): section 6
* Always over-abstraction -> guarentees

