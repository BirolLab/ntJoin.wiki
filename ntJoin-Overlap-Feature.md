# ntJoin Overlap Feature

As of ntJoin v1.1.0, adjacent sequences that have a putative overlap are detected, and the overlapping sequence trimmed. This avoids creating local misassemblies/duplications that occur when sequences are naively joined end-to-end.

## Overlap detection schematic
![](https://www.bcgsc.ca/downloads/btl/ntLink/ntjoin-esque_overlaps.png)