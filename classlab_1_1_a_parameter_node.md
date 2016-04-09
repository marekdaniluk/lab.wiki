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

[Properties](#properties) | [List of all
members](classlab_1_1_a_parameter_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.AParameterNode&lt; T &gt; Class Template Reference

</div>

</div>

</div>

<div class="contents">

Abstract, generic, base class for parameter nodes.
[More...](classlab_1_1_a_parameter_node.html#details)

Inherits [lab.ANode](classlab_1_1_a_node.html){.el}.

[]() Properties {#properties .groupheader}
---------------

string 
[Key](classlab_1_1_a_parameter_node.html#a79cf6b3c938ce73cdeb3371758ff1a73){.el}` [get, set]`
 
Gets/Sets key of parameter in
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}.
[More...](#a79cf6b3c938ce73cdeb3371758ff1a73)\
 
T 
[Value](classlab_1_1_a_parameter_node.html#a2b9f8168916657f2bdfe7d685658b5a9){.el}` [get, set]`
 
Gets/Sets static value to compare to global information in
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}.
[More...](#a2b9f8168916657f2bdfe7d685658b5a9)\
 
bool 
[DynamicValue](classlab_1_1_a_parameter_node.html#a15cefaee66eed398ac934c0f786b7fa6){.el}` [get, set]`
 
Gets/Sets a flag to compare to static or dynamic (another blackboard's
value) parameter. [More...](#a15cefaee66eed398ac934c0f786b7fa6)\
 
string 
[DynamicValueKey](classlab_1_1_a_parameter_node.html#ab7134bcec2687ba3f449a63e0b0849b4){.el}` [get, set]`
 
Gets/Sets key of parameter to compare to.
[More...](#ab7134bcec2687ba3f449a63e0b0849b4)\
 
[]() Additional Inherited Members {#additional-inherited-members .groupheader}
---------------------------------

![-](closed.png) Public Member Functions inherited from
[lab.ANode](classlab_1_1_a_node.html){.el}
abstract bool 
[Run](classlab_1_1_a_node.html#a31c58f2be597a8b3c0b4ee7beba5bde9){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#a31c58f2be597a8b3c0b4ee7beba5bde9)\
 
abstract bool 
[DebugRun](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#a5977a3529a5c36be622fc2c1159e15b0)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Abstract, generic, base class for parameter nodes.

[AParameterNode](classlab_1_1_a_parameter_node.html "Abstract, generic, base class for parameter nodes. "){.el}
is a type of
[ANode](classlab_1_1_a_node.html "Base abstract class for AiTree nodes. "){.el}
that checks global information from
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}.
It compares blackboard's values for two different ways. One way is to
compare to static value provided to parameter node, another way is to
compare to two different blackboard's values.

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a15cefaee66eed398ac934c0f786b7fa6 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ----------------------               | class="mlabel">set</span></span>     |
|   bool [lab.AParameterNode](classlab |                                      |
| _1_1_a_parameter_node.html){.el}&lt; |                                      |
|  T &gt;.DynamicValue                 |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ----------------------               |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets/Sets a flag to compare to static or dynamic (another blackboard's
value) parameter.

</div>

</div>

[](){#ab7134bcec2687ba3f449a63e0b0849b4 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ---------------------------          | class="mlabel">set</span></span>     |
|   string [lab.AParameterNode](classl |                                      |
| ab_1_1_a_parameter_node.html){.el}&l |                                      |
| t; T &gt;.DynamicValueKey            |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---------------------------          |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets/Sets key of parameter to compare to.

</div>

</div>

[](){#a79cf6b3c938ce73cdeb3371758ff1a73 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ---------------                      | class="mlabel">set</span></span>     |
|   string [lab.AParameterNode](classl |                                      |
| ab_1_1_a_parameter_node.html){.el}&l |                                      |
| t; T &gt;.Key                        |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---------------                      |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets/Sets key of parameter in
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}.

</div>

</div>

[](){#a2b9f8168916657f2bdfe7d685658b5a9 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ------------                         | class="mlabel">set</span></span>     |
|   T [lab.AParameterNode](classlab_1_ |                                      |
| 1_a_parameter_node.html){.el}&lt; T  |                                      |
| &gt;.Value                           |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ------------                         |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets/Sets static value to compare to global information in
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Parameter Nodes/AParameterNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [AParameterNode](classlab_1_1_a_parameter_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
