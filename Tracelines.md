Tracelines are used to perform hit detection, which is handled by the engine. It is one of the primary means of handling navigation and hit detection in the game.

## TraceResult
The TraceResult class stores trace results. Not all trace operations require the use of a TraceResult object.

### Properties

|Variable|Description|
|---|---|
|int fAllSolid|Flag telling whether the trace started and ended in a solid area. If true, the plane is not valid.|
|int fStartSolid|Flag telling whether the trace started in a solid area.|
|int fInOpen|Flag telling whether the trace ended in empty space.|
|int fInWater|Flag telling whether the trace ended in water.|
|float flFraction|How much of the trace's total distance was covered. 1.0 means it didn't hit anything.|
|Vector vecEndPos|End position. If flFraction is 1.0, this is invalid.|
|float flPlaneDist|Brush plane distance. This appears to be the dot product between the first plane point and the normal. Its purpose is unknown, and there are no known uses. If flFraction is 1.0, this is invalid. If the hit object is not a brush, this is invalid.|
|Vector vecPlaneNormal|Brush plane normal. If flFraction is 1.0, this is invalid. If the hit object is not a brush, this is invalid.|
|edict_t@ pHit|Hit entity. If flFraction is 1.0, this is null.|
|int iHitgroup|Studio model hit group. if flFraction is 1.0, this is invalid. If the hit object is not a studio model, this is invalid.|