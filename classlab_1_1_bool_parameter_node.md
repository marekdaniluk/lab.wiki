<div id="top">

<div id="titlearea">

+--------------------------------------+--------------------------------------+
| ![Logo](lab.png)                     | <div id="projectname">               |
|                                      |                                      |
|                                      | lab  <span                           |
|                                      | id="projectnumber">2016-03-28</span> |
|                                      |                                      |
|                                      | </div>                               |
|                                      |                                      |
|                                      | <div id="projectbrief">              |
|                                      |                                      |
|                                      | lightweight ai behaviour trees       |
|                                      | framework for Unity 3D               |
|                                      |                                      |
|                                      | </div>                               |
+--------------------------------------+--------------------------------------+

</div>

<div id="navrow1" class="tabs">

-   [<span>Main Page</span>](index.html)
-   [<span>Packages</span>](namespaces.html)
-   [<span>Classes</span>](annotated.html)

</div>

<div id="navrow2" class="tabs2">

-   [<span>Class List</span>](annotated.html)
-   [<span>Class Index</span>](classes.html)
-   [<span>Class Hierarchy</span>](hierarchy.html)
-   [<span>Class Members</span>](functions.html)

</div>

</div>

<div id="side-nav" class="ui-resizable side-nav-resizable">

<div id="nav-tree">

<div id="nav-tree-contents">

<div id="nav-sync" class="sync">

</div>

</div>

</div>

<div id="splitbar" class="ui-resizable-handle"
style="-moz-user-select:none;">

</div>

</div>

<div id="doc-content">

<div class="header">

<div class="summary">

[Public Types](#pub-types) | [Public Member Functions](#pub-methods) |
[Properties](#properties) | [List of all
members](classlab_1_1_bool_parameter_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.BoolParameterNode Class Reference

</div>

</div>

</div>

<div class="contents">

Parameter node that provides possibility for comparing
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}'s
bool values. [More...](classlab_1_1_bool_parameter_node.html#details)

Inherits [lab.AParameterNode&lt; bool
&gt;](classlab_1_1_a_parameter_node.html){.el}.

[]() Public Types {#public-types .groupheader}
-----------------

enum  
[BoolCondition](classlab_1_1_bool_parameter_node.html#afd8b79597d2ddb5fade353507a6fe813){.el}
{ **Equal**, **NotEqual** }
 
Enumeration for bool parameters of possible conditions to choose to
compare two values.
[More...](classlab_1_1_bool_parameter_node.html#afd8b79597d2ddb5fade353507a6fe813)\
 
[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[Run](classlab_1_1_bool_parameter_node.html#a2bbb719fd1daf21d3a79085ede8f8857){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#a2bbb719fd1daf21d3a79085ede8f8857)\
 
override bool 
[DebugRun](classlab_1_1_bool_parameter_node.html#a84f054789bec9d74e7b4d5132df78303){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#a84f054789bec9d74e7b4d5132df78303)\
 
[]() Properties {#properties .groupheader}
---------------

[BoolCondition](classlab_1_1_bool_parameter_node.html#afd8b79597d2ddb5fade353507a6fe813){.el} 
[Condition](classlab_1_1_bool_parameter_node.html#a21b55bd1292e98ff7b4718d27cfe9e85){.el}` [get, set]`
 
Sets/Gets condition to compare two bool values.
[More...](#a21b55bd1292e98ff7b4718d27cfe9e85)\
 
![-](closed.png) Properties inherited from [lab.AParameterNode&lt; bool
&gt;](classlab_1_1_a_parameter_node.html){.el}
string 
[Key](classlab_1_1_a_parameter_node.html#a79cf6b3c938ce73cdeb3371758ff1a73){.el}` [get, set]`
 
Gets/Sets key of parameter in AiBlackboard.
[More...](#a79cf6b3c938ce73cdeb3371758ff1a73)\
 
T 
[Value](classlab_1_1_a_parameter_node.html#a2b9f8168916657f2bdfe7d685658b5a9){.el}` [get, set]`
 
Gets/Sets static value to compare to global information in AiBlackboard.
[More...](#a2b9f8168916657f2bdfe7d685658b5a9)\
 
bool 
[DynamicValue](classlab_1_1_a_parameter_node.html#a15cefaee66eed398ac934c0f786b7fa6){.el}` [get, set]`
 
Gets/Sets a flag to compare to static or dynamic (another blackboard's
value) parameter. [More...](#a15cefaee66eed398ac934c0f786b7fa6)\
 
string 
[DynamicValueKey](classlab_1_1_a_parameter_node.html#ab7134bcec2687ba3f449a63e0b0849b4){.el}` [get, set]`
 
Gets/Sets key of parameter to compare to.
[More...](#ab7134bcec2687ba3f449a63e0b0849b4)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Parameter node that provides possibility for comparing
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}'s
bool values.

[BoolParameterNode](classlab_1_1_bool_parameter_node.html "Parameter node that provides possibility for comparing AiBlackboard's bool values. "){.el}
can check if two values are equal or not equal to each other.

</div>

Member Enumeration Documentation {#member-enumeration-documentation .groupheader}
--------------------------------

[](){#afd8b79597d2ddb5fade353507a6fe813 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">strong</span></span>  |
| ------------------------------------ |                                      |
| ----------------                     |                                      |
|   enum [lab.BoolParameterNode.BoolCo |                                      |
| ndition](classlab_1_1_bool_parameter |                                      |
| _node.html#afd8b79597d2ddb5fade35350 |                                      |
| 7a6fe813){.el}                       |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ------------------------------------ |                                      |
| ----------------                     |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Enumeration for bool parameters of possible conditions to choose to
compare two values.

</div>

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a84f054789bec9d74e7b4d5132df78303 .anchor}
<div class="memitem">

<div class="memproto">

  ---------------------------------------------- --- ---------------------------------------------------------- ---------------
  override bool lab.BoolParameterNode.DebugRun   (   [AiBlackboard](classlab_1_1_ai_blackboard.html){.el}       *parameters*,
                                                     IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt;    *trees*,
                                                     int                                                        *level*,
                                                     int                                                        *nodeIndex* 
                                                 )                                                              
  ---------------------------------------------- --- ---------------------------------------------------------- ---------------

</div>

<div class="memdoc">

Runs debug this node.

Parameters

:   ------------ ---------------------------------------------------------------------------------------------------------------------------------------------
      parameters   [AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el} with global parameters.
      trees        Readonly list with all ai trees.
      level        Level of how deep we are in this [AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
      nodeIndex    Index of current node in parent's node. If this is root, nodeIndex is 0.
      ------------ ---------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if current conditions of comparition succeed. Otherwise false.

</div>

</div>

[](){#a2bbb719fd1daf21d3a79085ede8f8857 .anchor}
<div class="memitem">

<div class="memproto">

  ----------------------------------------- --- -------------------------------------------------------------------- ---------------
  override bool lab.BoolParameterNode.Run   (   [AiBlackboard](classlab_1_1_ai_blackboard.html){.el}                 *parameters*,
                                                IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt;              *trees*,
                                                List&lt; [ATaskScript](classlab_1_1_a_task_script.html){.el} &gt;    *tasks* 
                                            )                                                                        
  ----------------------------------------- --- -------------------------------------------------------------------- ---------------

</div>

<div class="memdoc">

Runs this node.

Parameters

:   ------------ ---------------------------------------------------------------------------------------------------------------------------------------------
      parameters   [AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el} with global parameters.
      trees        Readonly list with all ai trees.
      tasks        List of task scripts to bind with.
      ------------ ---------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if current conditions of comparition succeed. Otherwise false.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a21b55bd1292e98ff7b4718d27cfe9e85 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ------------------------------------ | class="mlabel">set</span></span>     |
| ---------------------                |                                      |
|   [BoolCondition](classlab_1_1_bool_ |                                      |
| parameter_node.html#afd8b79597d2ddb5 |                                      |
| fade353507a6fe813){.el} lab.BoolPara |                                      |
| meterNode.Condition                  |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ------------------------------------ |                                      |
| ---------------------                |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Sets/Gets condition to compare two bool values.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Parameter Nodes/BoolParameterNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [BoolParameterNode](classlab_1_1_bool_parameter_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
