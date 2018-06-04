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

# 2. CoCoSim Blocks in JSON

Each block is uniquely identified by its block handle.
The \textsf{``BlockType"} field specifies the type of a block. 
%For example, an inport block of a CoCoSim model has a ``BlockType" ``Inport".
The blocks connectivity information is stored in the \textsf{``PortConnectivity"} field, where \textsf{``SrcBlock"} stores the handles of incoming blocks, whereas \textsf{``DstBlock"} stores the handles of destination blocks. 
The \textsf{``Origin\_path"} is the full path to the block in the CoCoSim model.
The value of \textsf{``Port"} of inports or outports is the position index in the inputs or outputs. 

Figure~\ref{cocosimmodel} shows an overview of a CoCoSim model ``unsafe\_1\_PP" and Figure~\ref{jsoninport} shows a snippet of its JSON representation. 
\textsf{``In1"} and \textsf{``In2"} are the names of the inport blocks; \textsf{``Inport"} is the type of block \textsf{``In1"}; and the handle is \textsf{``77.0003662109375"}, which is the unique identifier for \textsf{``In1"}. 
\textsf{``Out1"} is the outport of the block.
The data type of \textsf{``In1"} is stored in the attribute \textsf{``Outport"} of \textsf{``CompiledPortDataTypes"}, which is Boolean. 
Since \textsf{``In1"} is an inport of top most node, it only has destination blocks. 
The handles of its destination blocks are store as values \textsf{\{79.0003662109375, 92.0008544921875\}} in \textsf{``DstBlock"} of \textsf{``PortConnectivity"}. 
The \textsf{``Origin\_path"} of \textsf{``In1"} is \textsf{``unsafe\_1\_PP/In1"}.
\textsf{``In1"} has a ports value of 1, meaning it is the first input. 
Subsystem is a type of \textsf{subsystem}, which defines the relations among \textsf{``In1", ``In2"}, and \textsf{``Out1"}. 
Safety is an observer block that defines a property in terms of inputs and outputs of the subsystem block ``unsafe\_1\_PP". 
Safety\_term is a terminator block.

Figure~\ref{jsonsafety} shows a snippet of the observer block ``safety" in JSON, which is a type of subsystem block with the annotation type \textsf{``ensures"}.
It connects with \textsf{``SrcBlock"} with handles\textsf{ \{77.0003662109375, 78.0003662109375, 920008544921875\}}, which are the handles of inports \textsf{``In1"} and \textsf{``In2"} and outport \textsf{``Out1"} of the calling node \textsf{``unsafe\_1\_PP"},  and connects with \textsf{``DstBlock"} with handle \textsf{``91.000732421875"}, which is the handle of the terminator block \textsf{``Safety\_term"}. 

Figure~\ref{cocosimsafety} shows the CoCoSim model of the observer block \textsf{``Safety"} and Figure~\ref{jsonsafetybody} shows the definition of the observer block body in JSON, including 
three inports \textsf{``In1", ``In2"}, and \textsf{``Out1"}, an outport \textsf{``Safety"}, a logical operator \textsf{``AND"}, and a relational operator \textsf{``$>=$"}. 
Based on the connectivities defined in the port connectivity, \textsf{``Safety"} connects with the source block logical operator \textsf{``AND"}, the logical operator \textsf{``AND"} connects with the source blocks relational operator \textsf{``$>=$"} and the inport block \textsf{``Out1"}, and the relational operator \textsf{``$>=$"} connects
with the source block inports \textsf{``In1"} and \textsf{``In2"}. 
They all together comprise the expression: \textsf{Safety = Out1 AND (In1 $>=$ In2)}.