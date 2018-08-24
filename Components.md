h2.Single message

h3.SingleMessageProcessor
* implement:
  * runForMessage(IOMessage m)

h3.RumProcessor
* Fully automated analyser
* Fully automated export
* implement:
  * construct engine
  * specify exporters

h3. HistoricProcessor (obsolete?)
* Retains buffer
* implement:
  * runForMessageHistoric(List<IOMessage> range)
  * cleanHistory(List<IOMessage> range)

h2.Accumulators

h3.AccumulatorProcessor (obsolete?)
* accumulates stream of messages. Cuts off stream at timed interval
* Allows sorting of messages
* TODO run as RDD
* implement
  * sortRange(List<IOMessage range) //return range; is possible
  * runForRange(List<IOMessage range)

h3.MappedAccumulator
* "mimics" MapReduce
* TODO run as RDD
* Allows multiple MapReduce iterations before collecting
* Allows sorting of stream
  * TODO reserach sorting of individual streams
* implement:
  * MapReducer (1..*)
  * Collector (1)

  