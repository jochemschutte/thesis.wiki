# Terminology
* **metadata** auxiliary data sensors sends about itself, along with application data
* **data mining** extracting information out of large amounts of low-level data
* **window** relevant range in a stream
# Contemplations
* problem area is scalable (more and more sensors), so solution should be scalable (big data)
# Papers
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
### databases
* needs to deal with heterogeneous data
* relational db often slower
  * Hadoop
  * NoSQL
    * key-value
    * document-store
    * column-store
    * graph store
### storage layered architecture
* IoT data characteristics
  * Multisource, high heterogeneity (not that hetero)
  * Huge volume, dynamic flow
  * Low-level, low grade of information (density\\check)
    * Needs aggegated/combined data to extract information of semantic importance
  * high degree of inaccurate data
    * Might cause problems with individual sensor analysis
* Layers:
  1. (Perception)
  2. (Network)
  3. Data acquisition and integration
  4. Data storage
  5. Data management and mining
  6. application optimization
* [ref] data integration [8]
* extensive on challenges
* good analysis of DB technology
* Challenges
  1. Data representation models (RUM)
    * [ref 3]
    * event invormation management system [ref 7]
  2. Data storage
    1. Relational: bad for distributed
    2. NoSQL: pretty good, bad at ACID, bad for structured data, semi-bad processing
    3. HDFS: Good on all platforms
      * [ref 19] optimized sorting and accessing massive small XML files in HDFS
    4. main memory: decent
    5. Graph: probably too complicated due to low amount relations
### big data storage
* 3 'V'-characteristics big data
  1. Volume: size* nr users/devices
  2. Variety
  3. Velocity
    * (Occasional, frequent or real-time)
  4. (hidden: Value. Golden nugget of information)
* EMC [ref:15] defenition: big data [is] any attribute that challenges constraints of a system capability or business 
need.
* Challenges
  1. capture
  2. storage
  4. search
  5. analysis
  6. virtualization
* Data extraction 5 steps [ref: 29]
  1. **Define** the query
  2. **Search** the big data space for candidate data
  3. **Transform** the data (extract, transform and load)
  4. **Entity resolution** verify & select only relevant data
  5. **Answer the query/question**
* relational DB less efficient [with ref]
* stream processing
  * Google Pregel
### event information management system
* 2 components
  1. **EventWarehouse** collects and analyses events. Possibly transform to unique information object and detect correlation to define events
  2. **EventStore** calculator and descision maker
* Nice diagram of decision tree
* design steps:
  1. application requirement and specification
      1. What situation needs to be detected by the application
      2. What action should be taken
  2. Model retrieval and discovery
  3. Model alteration and design
      * User defined operations to combine information
  4. Application execution and monitoring
### Aurora: datastream management system
* Differences with respect to traditional DBMS
  * unpredictable model
  * finite window of in-bound data
  * real-time constraints and non-exact, approximate query results
  * more flexible optimizations needed (qos based iso response-time based)
  * ?push based queries iso pul lbased?
* Concepts:
  * non-cyclical graph computation (join, forks, etc)
  * store point that stores last x time of data passed though it. Ad hoc queries can connect to store point
### stream processing requirements
* requirements:
  1. Keep data moving. Processing should be done without costly store operation
  2. Use SQL-based stream query language. Due to proliferated use and proven principles. (StreamSQL)
  3. Be able to cope with stream imperfections (Delayed, not recieved, out-of-order data)
  4. Needs deterministic computation (niet heel sterk)
  5. Should have efficient store and read to persisted data (niet heel sterk)
  6. Availablity (niet heel sterk)
  7. Modular and scalable. Even on single core
  8. Should be able to cope with the data-load (no shit)
* Stream processing engines fastest and most applicable technology. Compared to Rule processes and DBMSs
Aurora: a new model
* Traditional DBMS
  1. HADP: Human-active, DBMS-passive
  2. Only current state is of interest
  3. SW triggers and alerts are considered second class citizen (added to spec later)
  4. Data is synchronised (present and in-order), and queries have exact answers
  5. Assumes applications do not require real-time services
* Monitoring applications cannot deal with these assumptions [direct quote: p1,r3]
* Data might need to be shed to filter most accurate and impactfull information
* Operators
  * filter (SELECT)
  * Aggregate (foldl)
  * union (combine two streams)
### HDFS for small files
  * HDFS file block is typically 64 megabytes
  * HDFS restrictions with small files. Much metadata, increased by file replication, in the NameNode. Huge increase in NameNode memory and communications between NameNode and DataNodes
    * address space limited by space in the NameNode
  * Basic approach
      1. merge small XML files into big files
      2. prefetch parts of XML files in client
      3. remerge files as they become more obsolete
  * Vermoedens:
    * Niet real-time. Aggegeert buffer en persist dan.
    * Lastig om relevante informatie bij elkaar te plaatsen
### benefits iot to cloud
* Cloud fixes limitations of IoT
### Google big table
* Four goals:
    !. Wide applicability
    2. Scalability
    3. High performance
    4. High availability
* Different to other relational db's  
    1. dynamic table layout controll
    2. supports reasoning of locality by key
* Big map, indexed by (row key, column key, timestamp)
* Automatic garbage collection
  * last X entries or only entries since Y
### spark streaming
* typical: record-at-a-time. Problems
    1. **Fault tolerance**. Needs replication. double hardware, limited fault tolerance capability
    2. **Consistency** of machines and computation state
    3. **Unification with batch processing**. Different aproaches require different implementations. Additionally difficult to combine batch data and streaming data.
* Solution: D-Streams (discretized streams). Treat streams as batches of small intervals.
### Boek aksit- IoT architecture
* Domain analysis
  1. Domain scoping
  2. Domain modelling
* Feature diagram?
* pub/sub vs. req/reply
* Integeration types/levels
* Deployment model
* MPTA algorithm?

## Resource models
### Boek Aksit
* [ref] resource models p.63 ref[2,89]
  * https://s3.amazonaws.com/academia.edu.documents/41785662/camera_ready1.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1529570241&Signature=vYuid%2BxGIeqRbm8LhjO3eV06Df8%3D&response-content-disposition=inline%3B%20filename%3DModeling_resources_in_a_UML-based_simula.pdf
  * http://www.mrtc.mdh.se/publications/1741.pdf
* resource aware component: p.64-65
* Resource utilisation model (RUM): section 6
* Always over-abstraction -> guarentees

