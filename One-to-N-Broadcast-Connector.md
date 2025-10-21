
Author(s): [Zuozhi Wang](https://github.com/zuozhi)

Reviewer(s): [Chen Li](https://github.com/chenlica)

## Synopsis

OneToNBroadcastConnector connects different operators by taking one input operator and providing different output operators the same tuples of the input operator.

## Status
As of 8/29/2016: **TO BE REVIEWED**

## Modules

```
edu.uci.ics.texera.dataflow.connector
```

## Related Issues and Pull Requests


## Description

OneToNBroadcastConnector "broadcast" the tuples from an operator to different operators. This connector caches the tuples from input operator in an in-memory list (for now). 

![one to n broadcast connector](https://docs.google.com/drawings/d/11Mp__aO0ChRukEVVcgXEGY0n4kDjfmjUSfIMcPfUAZs/pub?w=480&h=360)

==
Moved to https://github.com/apache/texera/discussions/3976