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

[Public Member Functions](#pub-methods) | [Properties](#properties) |
[List of all members](classlab_1_1_inverter_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.InverterNode Class Reference

</div>

</div>

</div>

<div class="contents">

Flow node that inverts result from run.
[More...](classlab_1_1_inverter_node.html#details)

Inherits [lab.AFlowNode](classlab_1_1_a_flow_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[AddNode](classlab_1_1_inverter_node.html#afa15110dbfb92b8e22c0f77fc24f3946){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Adds new node as child. There can be only one child for
[InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el},
so child will be overriden.
[More...](#afa15110dbfb92b8e22c0f77fc24f3946)\
 
override bool 
[RemoveNode](classlab_1_1_inverter_node.html#ad8c5e41869ded9d61af4f7c208b8ae5f){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Removes child node. [More...](#ad8c5e41869ded9d61af4f7c208b8ae5f)\
 
override [ANode](classlab_1_1_a_node.html){.el} 
[GetNode](classlab_1_1_inverter_node.html#a7b2e2f03fec6d8a7475f40dbbb31db65){.el}
(int i)
 
Gets child node. [More...](#a7b2e2f03fec6d8a7475f40dbbb31db65)\
 
override bool 
[Run](classlab_1_1_inverter_node.html#ae2cdfa768db77be8e27715cc09633733){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#ae2cdfa768db77be8e27715cc09633733)\
 
override bool 
[DebugRun](classlab_1_1_inverter_node.html#ab1f7a9d36c51450659a1cbc101984926){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#ab1f7a9d36c51450659a1cbc101984926)\
 
[]() Properties {#properties .groupheader}
---------------

override int 
[NodeCount](classlab_1_1_inverter_node.html#a9733c81564b671034af87e4181f1c9dc){.el}` [get]`
 
Gets count of child nodes.
[InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el}
can give only two values, 0 or 1.
[More...](#a9733c81564b671034af87e4181f1c9dc)\
 
![-](closed.png) Properties inherited from
[lab.AFlowNode](classlab_1_1_a_flow_node.html){.el}
abstract int 
[NodeCount](classlab_1_1_a_flow_node.html#a339222427d7893c73ab65df8bbf4bc2a){.el}` [get]`
 
Gets count of child nodes.
[More...](#a339222427d7893c73ab65df8bbf4bc2a)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Flow node that inverts result from run.

[InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el}
has only one child node. On run, it takes result of child node and
returns inverted value.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#afa15110dbfb92b8e22c0f77fc24f3946 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------ --- ------------------------- | class="mlabel">virtual</span></span> |
| ---------------- -------- --- --     |                                      |
|   override bool lab.InverterNode.Add |                                      |
| Node   (   [ANode](classlab_1_1_a_no |                                      |
| de.html){.el}    *node*   )          |                                      |
|   ---------------------------------- |                                      |
| ------ --- ------------------------- |                                      |
| ---------------- -------- --- --     |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Adds new node as child. There can be only one child for
[InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el},
so child will be overriden.

Parameters

:   ------ ------------------------------
      node   Node to be added as a child.
      ------ ------------------------------

<!-- -->

Returns
:   Always returns true.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#aaff6ccc127afe84e55965b4c66f15a83){.el}.

</div>

</div>

[](){#ab1f7a9d36c51450659a1cbc101984926 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------- --- ------------------------ | class="mlabel">virtual</span></span> |
| ---------------------------------- - |                                      |
| --------------                       |                                      |
|   override bool lab.InverterNode.Deb |                                      |
| ugRun   (   [AiBlackboard](classlab_ |                                      |
| 1_1_ai_blackboard.html){.el}       * |                                      |
| parameters*,                         |                                      |
|                                      |                                      |
|             IList&lt; [AiTree](class |                                      |
| lab_1_1_ai_tree.html){.el} &gt;    * |                                      |
| trees*,                              |                                      |
|                                      |                                      |
|             int                      |                                      |
|                                    * |                                      |
| level*,                              |                                      |
|                                      |                                      |
|             int                      |                                      |
|                                    * |                                      |
| nodeIndex*                           |                                      |
|                                      |                                      |
|         )                            |                                      |
|                                      |                                      |
|   ---------------------------------- |                                      |
| ------- --- ------------------------ |                                      |
| ---------------------------------- - |                                      |
| --------------                       |                                      |
+--------------------------------------+--------------------------------------+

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
:   True if child node debug run failed. Otherwise false.

Implements
[lab.ANode](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}.

</div>

</div>

[](){#a7b2e2f03fec6d8a7475f40dbbb31db65 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">virtual</span></span> |
| ---- --- ------ ----- --- --         |                                      |
|   override [ANode](classlab_1_1_a_no |                                      |
| de.html){.el} lab.InverterNode.GetNo |                                      |
| de   (   int    *i*   )              |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---- --- ------ ----- --- --         |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets child node.

Parameters

:   --- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
      i   Index of child node to get. [InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el} has one child node, so only 0 will work.
      --- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   Child node if i was 0 and child node was attached. Otherwise null.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#ac2876f32dafb3bb9b9d2a75e02f6d06e){.el}.

</div>

</div>

[](){#ad8c5e41869ded9d61af4f7c208b8ae5f .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --------- --- ---------------------- | class="mlabel">virtual</span></span> |
| ------------------- -------- --- --  |                                      |
|   override bool lab.InverterNode.Rem |                                      |
| oveNode   (   [ANode](classlab_1_1_a |                                      |
| _node.html){.el}    *node*   )       |                                      |
|   ---------------------------------- |                                      |
| --------- --- ---------------------- |                                      |
| ------------------- -------- --- --  |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Removes child node.

Parameters

:   ------ ---------------------------
      node   Child node to be removed.
      ------ ---------------------------

<!-- -->

Returns
:   True if provided node to remove is the current child node.
    Otherwise false.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#a0b57d07d96682e5ca6dd632be4036e3e){.el}.

</div>

</div>

[](){#ae2cdfa768db77be8e27715cc09633733 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -- --- ----------------------------- | class="mlabel">virtual</span></span> |
| ------------------------------------ |                                      |
| --- ---------------                  |                                      |
|   override bool lab.InverterNode.Run |                                      |
|    (   [AiBlackboard](classlab_1_1_a |                                      |
| i_blackboard.html){.el}              |                                      |
|     *parameters*,                    |                                      |
|                                      |                                      |
|        IList&lt; [AiTree](classlab_1 |                                      |
| _1_ai_tree.html){.el} &gt;           |                                      |
|     *trees*,                         |                                      |
|                                      |                                      |
|        List&lt; [ATaskScript](classl |                                      |
| ab_1_1_a_task_script.html){.el} &gt; |                                      |
|     *tasks*                          |                                      |
|                                      |                                      |
|    )                                 |                                      |
|                                      |                                      |
|                                      |                                      |
|   ---------------------------------- |                                      |
| -- --- ----------------------------- |                                      |
| ------------------------------------ |                                      |
| --- ---------------                  |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Runs this node.

Parameters

:   ------------ ---------------------------------------------------------------------------------------------------------------------------------------------
      parameters   [AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el} with global parameters.
      trees        Readonly list with all ai trees.
      tasks        List of task scripts to bind with task nodes.
      ------------ ---------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if child node failed. Otherwise false.

Implements
[lab.ANode](classlab_1_1_a_node.html#a31c58f2be597a8b3c0b4ee7beba5bde9){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a9733c81564b671034af87e4181f1c9dc .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -------                              | class="mlabel">get</span></span>     |
|   override int lab.InverterNode.Node |                                      |
| Count                                |                                      |
|   ---------------------------------- |                                      |
| -------                              |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets count of child nodes.
[InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el}
can give only two values, 0 or 1.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Flow Nodes/InverterNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [InverterNode](classlab_1_1_inverter_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
