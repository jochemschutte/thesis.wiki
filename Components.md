## Single message

### SingleMessageProcessor
* implement:
  * runForMessage(IOMessage m)

### RumProcessor
* Fully automated analyser
* Fully automated export
* implement:
  * construct engine
  * specify exporters

### HistoricProcessor (obsolete?)
* Retains buffer
* implement:
  * runForMessageHistoric(List<IOMessage> range)
  * cleanHistory(List<IOMessage> range)

## Accumulators

### AccumulatorProcessor (obsolete?)
* accumulates stream of messages. Cuts off stream at timed interval
* Allows sorting of messages
* TODO run as RDD
* implement
  * sortRange(List<IOMessage range) //return range; is possible
  * runForRange(List<IOMessage range)

### MappedAccumulator
* "mimics" MapReduce
* TODO run as RDD
* Allows multiple MapReduce iterations before collecting
* Allows sorting of stream
  * TODO reserach sorting of individual streams
* implement:
  * MapReducer (1..*)
  * Collector (1)

  