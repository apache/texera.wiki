Author: [Sripad Kowshik Subramanyam](https://www.github.com/sripadks)

## Synopsys
Implement an operator which takes in two other operators and tries to join their result's based on the constraints specified using a predicate.

## Status
As of 9/14/2016: **IN PROGRESS**

## Modules
```
edu.uci.ics.textdb.dataflow.common
edu.uci.ics.textdb.dataflow.join
```
## Related Issues
https://github.com/TextDB/textdb/issues/111

## Description
Join Operator performs the join of a certain field of the results of two other operators passed to it based on constraints passed by the user. The field to join upon and the constraints to be satisfied are specified using `JoinPredicate`. The `getNextTuple()` method is used to get the next result of the operator.

Currently supported predicates are:
* `JoinDistancePredicate`: Takes in the attribute that specifies the ID, the attribute of the field to perform the join on and a distance threshold. If the distance between two spans of the field of results to be joined is within threshold, join is performed.

## TODOs
* Implement sorting of spans fo the results in order to improve performance of the operator.
* Implement other kinds of predicates to increase the robustness and utility of the operator.