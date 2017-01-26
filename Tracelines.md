Tracelines are used to perform hit detection, which is handled by the engine. It is one of the primary means of handling navigation and hit detection in the game.

## TraceResult
The TraceResult class stores trace results. Not all trace operations require the use of a TraceResult object.

### Properties

|Variable|Description|
|---|---|
|int fAllSolid|Flag telling whether the trace started and ended in a solid area. If true, the plane is not valid.|
