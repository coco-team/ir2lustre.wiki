1. # JSON Representation of CoCoSim Models
CoCoSim supports a subset of the blocks provided by the Simulink toolset. 
A CoCoSim model is a visualization of a set of Simulink blocks declarations, their connectivities and Stateflows.
The translation supports a subset of CoCoSim functional blocks including Vector Concatenate, Selector, Constant, Data Type Conversion, Demux, Logic, Math, MinMax, Mux, Product, Relational Operator, Rounding, Sum, Switch and UnitDelay. 
In addition to the list of functional blocks, we extends Simulink with contract blocks to allow modeling \textsf{assume, guarantee, mode, requires} and \textsf{ensures}, which are essentially Subsystem blocks in Simulink. 
One of the goals of CoCoSim is to verify properties about the model. 
A property is encoded in \textsf{Observer} block, which is a subsystem block in Simulink. 

The front end of CoCoSim translates a CoCoSim model to an intermediate representation in JSON. 
The root of the JSON file consists of meta information about the model including the file path, the sample time of the CoCoSim model and the date of the model generated, and the definition of top-level block.
The top-level block definition is defined as a pair of block identifier and a value, where value stores its content information.