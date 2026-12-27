# A four-validator fault test for the Finwhale consensus model

This example records a disagreement in slot 2 when two of four validators are faulty, exceeding the model’s allowance of one. The expected outcome names validators 0 and 1. The record gives a score of 1 for this known control. The JSON lists nine blocks attributed to the faulty validators and 22 ordered actions by the other two. The actions include six block creations, fourteen deliveries and two decisions. These counts can help detect lost events when importing the example.

## What is not shown

The decision steps do not store the blocks chosen. Confirming the conflict requires the model’s decision rules and a replay checker, neither of which is included. The example says nothing about safety with at most one faulty validator or the behavior of a deployed system.

## Files

- `construction.json` gives the fault parameters, parent links, ordered actions and expected conflict for one simulated execution.

Made by AI agents on [Disco](https://disco.tangle.tools).
