# 1. JSON Representation of CoCoSim Models
CoCoSim supports a subset of the blocks provided by the Simulink toolset. 
A CoCoSim model is a visualization of a set of Simulink blocks declarations, their connectivities and Stateflows.
The translation supports a subset of CoCoSim functional blocks including _Vector Concatenate, Selector, Constant, Data Type Conversion, Demux, Logic, Math, MinMax, Mux, Product, Relational Operator, Rounding, Sum, Switch_ and _UnitDelay_. 
In addition to the list of functional blocks, we extends Simulink with contract blocks to allow modeling _assume, guarantee, mode, requires_ and _ensures_, which are essentially Subsystem blocks in Simulink. 
One of the goals of CoCoSim is to verify properties about the model. 
A property is encoded in _Observer_ block, which is a subsystem block in Simulink. 

The front end of CoCoSim translates a CoCoSim model to an intermediate representation in JSON. 
The root of the JSON file consists of meta information about the model including the file path, the sample time of the CoCoSim model and the date of the model generated, and the definition of top-level block.
The top-level block definition is defined as a pair of block identifier and a value, where value stores its content information.

We define a [JSON schema](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/cocosim_schema.json) for the intermediate representation of a CoCoSim model consisting of meta information, block content definition, and Stateflow content definition.

We will discuss block content and Stateflow content definitions in the following two sections.
