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

## 1.1 CoCoSim Blocks in JSON

Each block is uniquely identified by its block handle. The <span
class="sans-serif">“BlockType"</span> field specifies the type of a
block. The blocks connectivity information is stored in the <span
class="sans-serif">“PortConnectivity"</span> field, where <span
class="sans-serif">“SrcBlock"</span> stores the handles of incoming
blocks, whereas <span class="sans-serif">“DstBlock"</span> stores the
handles of destination blocks. The <span
class="sans-serif">“Origin\_path"</span> is the full path to the block
in the CoCoSim model. The value of <span
class="sans-serif">“Port"</span> of inports or outports is the position
index in the inputs or outputs.

Figure [1](#figure1) shows an overview of a CoCoSim model “safe\_1\_PP".

<a id="figure1">![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety000.png "CoCoSim Model")</a>

<p align="center"><b>Figure 1: An overview of a CoCoSim model “unsafe\_1\_PP" </b></p>

Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/In1.png" data-reference-type="ref" data-reference="jsoninport">[JSON Representation]</a>
shows a snippet of its JSON representation. 

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/In1.png "JSON Representation of CoCoSim Model")

<span
class="sans-serif">“In1"</span> and <span
class="sans-serif">“In2"</span> are the names of the inport blocks;
<span class="sans-serif">“Inport"</span> is the type of block <span
class="sans-serif">“In1"</span>; and the handle is <span
class="sans-serif">“77.0003662109375"</span>, which is the unique
identifier for <span class="sans-serif">“In1"</span>. <span
class="sans-serif">“Out1"</span> is the outport of the block. The data
type of <span class="sans-serif">“In1"</span> is stored in the attribute
<span class="sans-serif">“Outport"</span> of <span
class="sans-serif">“CompiledPortDataTypes"</span>, which is Boolean.
Since <span class="sans-serif">“In1"</span> is an inport of top most
node, it only has destination blocks. The handles of its destination
blocks are store as values <span class="sans-serif">{79.0003662109375,
92.0008544921875}</span> in <span class="sans-serif">“DstBlock"</span>
of <span class="sans-serif">“PortConnectivity"</span>. The <span
class="sans-serif">“Origin\_path"</span> of <span
class="sans-serif">“In1"</span> is <span
class="sans-serif">“unsafe\_1\_PP/In1"</span>. <span
class="sans-serif">“In1"</span> has a ports value of 1, meaning it is
the first input. Subsystem is a type of <span
class="sans-serif">subsystem</span>, which defines the relations among
<span class="sans-serif">“In1", “In2"</span>, and <span
class="sans-serif">“Out1"</span>. Safety is an observer block that
defines a property in terms of inputs and outputs of the subsystem block
“unsafe\_1\_PP". Safety\_term is a terminator block.

Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety.png" data-reference-type="ref" data-reference="jsonsafety">[jsonsafety]</a>
shows a snippet of the observer block “safety" in JSON, which is a type
of subsystem block with the annotation type <span
class="sans-serif">“ensures"</span>. 

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety.png "Safety Block in JSON")

It connects with <span
class="sans-serif">“SrcBlock"</span> with handles <span
class="sans-serif">{77.0003662109375, 78.0003662109375,
920008544921875}</span>, which are the handles of inports <span
class="sans-serif">“In1"</span> and <span
class="sans-serif">“In2"</span> and outport <span
class="sans-serif">“Out1"</span> of the calling node <span
class="sans-serif">“unsafe\_1\_PP"</span>, and connects with <span
class="sans-serif">“DstBlock"</span> with handle <span
class="sans-serif">“91.000732421875"</span>, which is the handle of the
terminator block <span class="sans-serif">“Safety\_term"</span>.

Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety0.png" data-reference-type="ref" data-reference="cocosimsafety">[cocosimsafety]</a>
shows the CoCoSim model of the observer block <span
class="sans-serif">“Safety"</span>.

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety0.png "CoCoSim Model of Safety Property")

Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety1.png" data-reference-type="ref" data-reference="jsonsafetybody">[jsonsafetybody1]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety2.png" data-reference-type="ref" data-reference="jsonsafetybody">[jsonsafetybody2]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety3.png" data-reference-type="ref" data-reference="jsonsafetybody">[jsonsafetybody3]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety4.png" data-reference-type="ref" data-reference="jsonsafetybody">[jsonsafetybody4]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety5.png" data-reference-type="ref" data-reference="jsonsafetybody">[jsonsafetybody5]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/safety6.png" data-reference-type="ref" data-reference="jsonsafetybody">[jsonsafetybody6]</a>
shows the definition of the observer block body in JSON, including three
inports <span class="sans-serif">“In1", “In2"</span>, and <span
class="sans-serif">“Out1"</span>, an outport <span
class="sans-serif">“Safety"</span>, a logical operator <span
class="sans-serif">“AND"</span>, and a relational operator <span
class="sans-serif">“ &gt; ="</span>. Based on the connectivities defined
in the port connectivity, <span class="sans-serif">“Safety"</span>
connects with the source block logical operator <span
class="sans-serif">“AND"</span>, the logical operator <span
class="sans-serif">“AND"</span> connects with the source blocks
relational operator <span class="sans-serif">“ &gt; ="</span> and the
inport block <span class="sans-serif">“Out1"</span>, and the relational
operator <span class="sans-serif">“ &gt; ="</span> connects with the
source block inports <span class="sans-serif">“In1"</span> and <span
class="sans-serif">“In2"</span>. They all together comprise the
expression: <span class="sans-serif">Safety = Out1 AND (In1  &gt; =
In2)</span>.

### A List of supported Simulink blocks: 
_Subsystem, Vector Concatenate, Selector, Constant, Data Type Conversion, Demux, Logic, Math, MinMax, Mux, Product, Relational Operator, Rounding, Sum, Switch_ and _UnitDelay_

## 1.2 CoCoSim Stateflow in JSON

A Stateflow is defined as the value of <span
class="sans-serif">StateflowContent</span> in JSON. The translation
supports <span class="sans-serif">Data</span>, <span
class="sans-serif">States</span>, <span
class="sans-serif">Junctions</span>, and <span
class="sans-serif">Truthtables</span>, where each of them is an array of
items as shown in the example in
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/stateflow_json.png" data-reference-type="ref" data-reference="stateflow_json">[stateflow_json]</a>,
where <span class="sans-serif">Data</span> defines input, output, and local
variables used in the Stateflow, <span class="sans-serif">States</span>
defines state information and its composition such as state path,
substates inside and transitions out of it, whereas <span
class="sans-serif">Junctions</span> defines transitions associated with
condition, condition actions and transition actions.
![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/stateflow_json.png "Stateflow in JSON")

# 2. Mapping from Basic CoCoSim Blocks to Lustre Constructs

Figure <a href="#basicmapping" data-reference-type="ref" data-reference="basicmapping">[basicmapping]</a>
shows a mapping from basic CoCoSim blocks to their equivalent
representations in Lustre, which is currently supported by the
translator.

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/basicmapping.png "Basic Blocks Mapping")

## 2.1 CoCoSim constructs to Lustre constructs

#### Subsystem, Inport, and Outport

Subsystems create a hierarchical model comprising many layers. A
subsystem is a set of blocks that you replace with a single <span
class="sans-serif">Subsystem</span> block. Subsystem normally consists
of a set of inports and a set of outports, where outports are defined by
using inports and other blocks. In principle, almost all subsystems are
translated into nodes in Lustre with inports being the inputs and
outports being the outputs except for the observer subsystems and other
minor blocks. The order of inputs and outputs are maintained during the
translation. The hierarchical information about the model is translated
into node calls.

An exception would be the observer node. It will be inlined in the
calling node as property statements instead of translating them as
separate nodes.

<span class="sans-serif">- -%PROPERTY “property name"
property\_expression</span>

The <span class="sans-serif">property name</span> is the output variable
name corresponding to the property, and the property expression is
translated by substituting the input and output variables by concrete
ones.

The translation is initiated by translating the outports backwardly.
Each outport and its connected expressions are translated into an
equation, where the outport is the output of the equation and the right
hand side of the equation is the definition of the output. The right
hand side expression is translated recursively.
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/lus0.png" data-reference-type="ref" data-reference="lus">[LustreProgram0]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/lus1.png" data-reference-type="ref" data-reference="lus1">[LustreProgram1]</a>
<a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/lus2.png" data-reference-type="ref" data-reference="lus2">[LustreProgram2]</a>
shows the Lustre programs translated from the CoCoSim model
“unsafe\_1\_PP". Each expression is defined in terms of the following
operators. We will describe the mappings of those operators in Lustre in
the following paragraphs.

#### Subsystem

Typically, if a subsystem is within another subsystem, it will be
translated as a node call.

#### Relational Operators

Relational operators greater than, less than, equal to, not equal to,
greater than or equal to, and less than or equal to are translated into
their counterparts (&gt;,&lt;,=, &lt; &gt;, &gt; =, &lt; =) in Lustre.

#### Logical Operators

Logical operators <span class="sans-serif">AND, OR, NOT</span> and <span
class="sans-serif">XOR</span> are translated into Lustre operators <span
class="sans-serif">and, or, not</span> and <span
class="sans-serif">xor</span>. Logical operators <span
class="sans-serif">NAND, NOR</span>, and <span
class="sans-serif">NXOR</span> are represented by using Lustre operators
<span class="sans-serif">NOT</span> and <span class="sans-serif">AND,
OR, XOR</span>.

#### Mathematical Operators

Mathematical operators sum, subtract, multiply, divide and mod are
translated into <span class="sans-serif">+</span>, <span
class="sans-serif">-</span>, <span class="sans-serif">\*</span>, <span
class="sans-serif">div</span> and <span class="sans-serif">mod</span>
respectively. Operator Gain is translated into <span
class="sans-serif">\*</span>. Operator Abs is translated into a node
Abs. Operator Minmax is translated into a node Min or Max depending on
the semantics of the subsystem. Operator CompareToZero/Constant is
translated into a Lustre expression to compare to zero or a constant.

#### Time Operators

Operators Memory and UnitDelay are translated into the same time
operator <span class="sans-serif">pre</span> with the values of First
and X0 as their initial conditions respectively. Since Memory and
UnitDelay may introduce the circular dependency issue, we create local
variables for the portion of expression under <span
class="sans-serif">pre</span> to break the circular dependency if any.

#### Vector/Matrix Related Operators

Vector Concatenation, Selector, Demux and Mux are translated into array
operations in Lustre based on their semantics. The translation currently
supports vector/matrix concatenation horizontally and vertically. Vector
selector is represented by using access notations for array elements in
Lustre, similarly for Demux and Mux.

#### Rounding and Data Type Conversion

Rounding blocks including <span class="sans-serif">Floor, Ceil,
Round</span>, and <span class="sans-serif">Fix</span> are translated as
Lustre Nodes. Since Kind 2 supports conversion between Real and Integer
by using two keywords <span class="sans-serif">"real"</span> and <span
class="sans-serif">"int"</span>, we use them to create a node to encode
the operator <span class="sans-serif">floor</span> as
*f**l**o**o**r* = real(int *x*), where *x* and *f**l**o**o**r* are both
real numbers and *f**l**o**o**r* is the result of applying operator
<span class="sans-serif">floor</span> on *x*. And the <span
class="sans-serif">ceil</span> block is encoded in terms of <span
class="sans-serif">floor</span> as *c**e**i**l* =  − floor( − *x*).
Round block is translated to a node <span
class="sans-serif">round</span> with its body equation defined as
*r**o**u**n**d* = if *x* &gt;  = 0.0 then ceil(abs(*x*)) <span
class="sans-serif">else</span>  − ceil(abs(*x*)), where <span
class="sans-serif">abs</span> is a Lustre node to compute the absolute
value of the input. Fix block is translated to a node <span
class="sans-serif">fix</span> with its body equation defined as
*f**i**x* = if *x* &gt;  = 0.0 then floor(abs(*x*)) <span
class="sans-serif">else</span>  − floor(abs(*x*)). Data Type Conversion
block is translated either using keywords <span
class="sans-serif">real</span> and <span class="sans-serif">int</span>
or Lustre library nodes. For data types conversions between integer and
real numbers, we use keywords <span class="sans-serif">real</span> and
<span class="sans-serif">int</span> respectively. For data types
conversions between <span class="sans-serif">bool</span> and <span
class="sans-serif">integer(real)</span>, we use library nodes <span
class="sans-serif">bool\_to\_int, bool\_to\_real, int\_to\_bool</span>
and <span class="sans-serif">real\_to\_bool</span> respectively, where
<span class="sans-serif">bool\_to\_int</span> and <span
class="sans-serif">bool\_to\_real</span> are defined as
*o**u**t**p**u**t*= <span class="sans-serif">if</span> *i**n**p**u**t*
<span class="sans-serif">then</span> 1(1.0) <span
class="sans-serif">else</span> 0(0.0) , and <span
class="sans-serif">int\_to\_bool</span> and <span
class="sans-serif">real\_to\_bool</span> are defined as
*o**u**t**p**u**t*= <span class="sans-serif">if</span>
*i**n**p**u**t* = 0(0.0) <span class="sans-serif">then</span>
*t**r**u**e* <span class="sans-serif">else</span> *f**a**l**s**e*.

#### Conditional Operators

Operator SwitchCase is translated into <span class="sans-serif">if ⋯
then ⋯ else if ⋯ then ⋯</span> . For the IF operator, the conditional
expressions are translated separately using the expression parser
*ParBoiled* as the conditional expressions are in the string format. The
expressions are defined by the syntax in
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/grammar.png" data-reference-type="ref" data-reference="fig:grammar">[fig:grammar]</a>.

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/grammar.png "Condition Grammar")

When parsing the expressions, the expression will be constructed as an
abstract syntax tree. As we traverse the abstract syntax tree, the
variables will be substituted by the concrete expressions corresponding
to them.

## 2.2 Types

Types in CoCoSim models are not strictly defined. They can be mixed
compared, i.e., an integer can compare to a Boolean. However, Lustre
language is a strictly typed language. To be better handle types in
CoCoSim models, we define six auxiliary functions for converting typed
expressions. They are <span class="sans-serif">bool\_to\_int,
bool\_to\_real, int\_to\_bool, real\_to\_bool, real\_to\_int</span> and
<span class="sans-serif">int\_to\_real</span>.

While translating expressions comparisons, if two different typed
expressions, their types will be lifted to the highest type. If Boolean
typed expressions are compared, they will be converted to integer and
compare. For example, in the “unsafe\_1\_PP" model, since the inputs In1
and In2 are Boolean types but we are comparing them, we need to lift
their types to integer by wrapping them with <span
class="sans-serif">bool\_to\_int</span> and do the comparison
afterwards. If an expression is typed with Integer or Real and it is
used as Boolean in the model, it will be lowered to a Boolean by calling
the function <span class="sans-serif">int\_to\_bool</span> or <span
class="sans-serif">real\_to\_bool</span>.

## 2.3 Translation of CoCoSim contracts

The Kind 2 contracts are introduced as additional features for modeling
CoCoSim models. They are encapsulated in <span
class="sans-serif">Subsystem</span> blocks and are accessible by using
customized blocks. To distinguish different contract blocks, we use the
<span class="sans-serif">“ContractBlockType"</span> in JSON to indicate
whether a block is an <span class="sans-serif">assume</span>, <span
class="sans-serif">guarantee</span>, <span
class="sans-serif">mode</span>, <span
class="sans-serif">requires</span>, or <span
class="sans-serif">ensures</span> block. The contract block always
returns a Boolean variable <span class="sans-serif">valid</span>. The
translation ignores the output variable <span
class="sans-serif">valid</span> and construct the signature of the
contract by identifying with the signature of the calling node. The
translation of expressions of contracts is the same as translating
expressions in the subsystem blocks.

Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/contract.png" data-reference-type="ref" data-reference="contractmodel">[contractmodel]</a>
shows a CoCoSim model “bacterialPopulation" using contracts. 

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/contract.png "CoCoSim Contract Model")

The contract body definition is shown in
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/contract1.png" data-reference-type="ref" data-reference="contractdef">[contractdef]</a>,
where it has one <span class="sans-serif">assume</span>, two <span
class="sans-serif">guarantees</span>, and three <span
class="sans-serif">mode</span> connecting to the <span
class="sans-serif">validator</span> block. The <span
class="sans-serif">validator</span> block always has an outport <span
class="sans-serif">valid</span>.

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/contract1.png "CoCoSim Contract Model")


Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/jsoncontract.png" data-reference-type="ref" data-reference="jsoncontract">[jsoncontract]</a>
and
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/jsoncontractdef.png" data-reference-type="ref" data-reference="jsoncontractdef">[jsoncontractdef]</a>
are the overview of CoCoSim model <span
class="sans-serif">“bacterialPopulation"</span> and its contract
definition in JSON respectively. 

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/jsoncontract.png "CoCoSim Contract Model")
![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/jsoncontractdef.png "CoCoSim Contract Model")

The Lustre programs translated from the
JSON model of the bacterialPopulation are shown
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/lusnodecon.png" data-reference-type="ref" data-reference="lusnodecon">[lusnodecon]</a> <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/luscon.png" data-reference-type="ref" data-reference="luscon">[luscon]</a>.

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/lusnodecon.png "Contract in Lustre")


![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/luscon.png "Contract in Lustre")

## 2.4 Translation of Stateflow Charts

Stateflow is an extension of Simulink for modeling and simulating
decision logic based on state machines and flow charts. Stateflow
including state transition diagrams, flow charts, state transition
tables, and truth tables, allows to model how your system reacts to
events, conditions, and external inputs. Stateflow can also be used to
model state machines and its behaviors.
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/sf.png" data-reference-type="ref" data-reference="sf">[Stateflow]</a>
shows a stateflow example, which has 4 states start, decreasing,
increasing, and stable and a junction. 

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/sf.png "A Stateflow Example")

Each state transits to the same
junction without any condition. The junction transits to decrease,
stable, or increase state depending on the condition, whether <span
class="sans-serif">population</span> is greater than, equal to or less
than 32.0. Stateflow is translated into Lustre automaton based on its
semantics.

### 2.4.1 Translation of States

Staeflow has two types of states: exclusive and parallel. State can be
nested in another state. Each state has nine different actions i.e.,
Entry, During, Exit, Bind, On, OnAfter, OnBefore, OnAt, and OnEvery.
Among those, the translation currently only supports Entry, During and
Exit actions. Stateflow State is translated into an automaton state in
Lustre with its during actions as its body equations. An initialization
state is created with the Entry actions of the first state of the system
as its body equations. A center point state is created as the initial
state to control the transitions. A transition in Stateflow charts is
encoded as a strong transition in Lustre “<span
class="sans-serif">unless</span> condExpr <span
class="sans-serif">restart</span> stateName".

We create a state id for each original state of the system with 0 being
the id for the initialization state. We currently support exclusive
states with no nested states. For each simple transition from a state
<span class="sans-serif">src</span> to another state <span
class="sans-serif">dest</span> with a condition <span
class="sans-serif">condExpr</span>, condition actions <span
class="sans-serif">condActions</span> and transition actions <span
class="sans-serif">transitActions</span>, we create a Lustre automaton
state <span class="sans-serif">src\_to\_dest</span> with condition
actions <span class="sans-serif">condActions</span>, transition actions
<span class="sans-serif">transitActions</span>, the Exit actions of
<span class="sans-serif">src</span> and the Entry actions of <span
class="sans-serif">dest</span> being its body equations. At each Lustre
automaton state, we set the next active state id to the id of the
destination state. For example, at the state <span
class="sans-serif">src\_to\_dest</span>, we would set the next active
state id to the id of the <span class="sans-serif">dest</span> state.
After executing all the actions, each state will go back to the center
point state via weak transition “<span class="sans-serif">unless</span>
true <span class="sans-serif">restart</span> center\_point\_state".

The execution order of transitions in the Stateflow is maintained in the
strong transitions of the initial Lustre automaton state by following
the 12 o’clock rule in Stateflow chart. The transition at 12 o’clock is
evaluated first and the rest is evaluated from top to bottom and from
left to right. Therefore, we put the transition condition of the
transition at 12 o’clock at the top and the rest is listed following
from top to bottom and from left to right.

### 2.4.2 Translation of Junctions

A junction is a decision point for transitions. Junctions are compressed
to simple transitions to states based on its semantics. A simple
transition is defined as a transition from a state to another state
based on some condition.
Figure <a href="#sf1" data-reference-type="ref" data-reference="sf1">[Conversion of Stateflow Charts]</a>
shows a conversion from a stateflow chart with junctions to an
equivalent one without junctions. 

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/sf1.png "Original CoCoSim Model")
![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/sf2.png "Original CoCoSim Model")

Compression of junctions follows the
evaluation rule of junctions in stateflow charts. Consider the example
in
In the above Figure,
there are 4 states and 1 junction in the original stateflow chart on the
left, where S1 is the start state. At the beginning of the system clock
tick, the system starts evaluating C1 and C2, if C1 and C2 are both
valid, it execute S1’s exit actions, Ac1, Ac2, At1, At2 and entB() and
set the next active state id to the id of S2. In this case, we compress
together conditions C1 and C2 on the junction, and create a new state
<span class="sans-serif">S1\_exit\_to\_S2\_entry</span> with S1’s exit
actions, Ac1, Ac2, At1, At2 and entB() being its body equations.
Similarly, if C2 is valid and C3 is valid, the system execute S1’s exit
actions, Ac1, Ac3, At1, At3 and entC() and set the next active state id
to the id of S3, and we create a new state for the transition from S1 to
S3. If C2 and C3 are both invalid and C1 is valid, the system execute
Ac1 and set the next active state id to the id of S1. If C1 is invalid
and C4 is valid, the system execute S1’s exit actions, Ac4, At4, and
entD(). Otherwise, it will stay in S1 and execute S1’s During actions.
Figure <a href="https://github.com/coco-team/ir2lustre/blob/master/docs/figures/automaton.png" data-reference-type="ref" data-reference="automaton">[automaton]</a>
shows the Lustre automaton for the stateflow in above
Figure.

![alt text](https://github.com/coco-team/ir2lustre/blob/master/docs/figures/automaton.png "Lustre Automaton")

## 2.5 Mapping Information

The translation yields a JSON file for mapping purpose between the input
Simulink model and the output Lustre program. For each subsystem block
except for the observer block in Simulink, the translation generates its
origin path in the Simulink model and its node name in Lustre as the
values for <span class="sans-serif">OriginPath</span> and <span
class="sans-serif">NodeName</span> in JSON respectively. And for each
inport and outport of a subsystem block, it also generates its variable
name in the Lustre program as the value for <span
class="sans-serif">VariableName</span> additionally. For each contract
block, the translation produces its <span
class="sans-serif">OriginPath</span> in the Simulink model and its
contract name <span class="sans-serif">ContractName</span> in Lustre
with inports and outports names as <span
class="sans-serif">VariableName</span> in JSON. The translation
generates a property name and index for each assumption and guarantee as
the values of <span class="sans-serif">PropertyName</span> and <span
class="sans-serif">Index</span> in addition to its <span
class="sans-serif">OriginPath</span> and <span
class="sans-serif">ContractName</span>. For each require and ensure in a
mode of a contract, it produces its origin path, contract name,
require/ensure name, mode name and index as the values of <span
class="sans-serif">OriginPath</span>, <span
class="sans-serif">ContractName</span>, <span
class="sans-serif">PropertyName</span>, <span
class="sans-serif">Index</span> and <span
class="sans-serif">ModeName</span>.