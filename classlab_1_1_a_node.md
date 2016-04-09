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

[Public Member Functions](#pub-methods) | [List of all
members](classlab_1_1_a_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.ANode Class Reference<span class="mlabels"><span
class="mlabel">abstract</span></span>

</div>

</div>

</div>

<div class="contents">

Base abstract class for
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
nodes. [More...](classlab_1_1_a_node.html#details)

Inherits ScriptableObject.

Inherited by [lab.AFlowNode](classlab_1_1_a_flow_node.html){.el},
[lab.AParameterNode&lt; T
&gt;](classlab_1_1_a_parameter_node.html){.el},
[lab.TaskNode](classlab_1_1_task_node.html){.el}, and
[lab.TreeNode](classlab_1_1_tree_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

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

Base abstract class for
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
nodes.

Unity does not serialize interfaces, but it works with assets that
inherits from ScriptableObjects. Every node is an asset that is part of
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}
asset. Because of that, you cannot share nodes between behaviours. Node
system uses Composite pattern, that means we have composites named
[AFlowNode](classlab_1_1_a_flow_node.html "Abstract, base class for flow nodes. "){.el}
and other types of nodes that are leafs in
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a5977a3529a5c36be622fc2c1159e15b0 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
|  --- ------------------------------- | class="mlabel">pure                  |
| --------------------------- -------- | virtual</span></span>                |
| -------                              |                                      |
|   abstract bool lab.ANode.DebugRun   |                                      |
|  (   [AiBlackboard](classlab_1_1_ai_ |                                      |
| blackboard.html){.el}       *paramet |                                      |
| ers*,                                |                                      |
|                                      |                                      |
|      IList&lt; [AiTree](classlab_1_1 |                                      |
| _ai_tree.html){.el} &gt;    *trees*, |                                      |
|                                      |                                      |
|      int                             |                                      |
|                             *level*, |                                      |
|                                      |                                      |
|      int                             |                                      |
|                             *nodeInd |                                      |
| ex*                                  |                                      |
|                                      |                                      |
|  )                                   |                                      |
|                                      |                                      |
|   ---------------------------------- |                                      |
|  --- ------------------------------- |                                      |
| --------------------------- -------- |                                      |
| -------                              |                                      |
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
:   True if debug run succeed. Otherwise false.

Implemented in
[lab.RepeaterNode](classlab_1_1_repeater_node.html#af43e6636aee43a98309e8a789d403b0d){.el},
[lab.SelectorNode](classlab_1_1_selector_node.html#ace595911efa9546cebc22894bb35f6e8){.el},
[lab.SequenceNode](classlab_1_1_sequence_node.html#a96e2f7ef18763b31a547f111ab8e80d9){.el},
[lab.SucceederNode](classlab_1_1_succeeder_node.html#a930af9cf6f9cb3cb9dde186151a0a5a7){.el},
[lab.InverterNode](classlab_1_1_inverter_node.html#ab1f7a9d36c51450659a1cbc101984926){.el},
[lab.TaskNode](classlab_1_1_task_node.html#aa007935ec3a725a0f1ed57a1f90c44d5){.el},
and
[lab.TreeNode](classlab_1_1_tree_node.html#a845b3c7a6c76924223219438e4a51274){.el}.

</div>

</div>

[](){#a31c58f2be597a8b3c0b4ee7beba5bde9 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ----------------------------- ---  | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">pure                  |
| -------------------------------- --- | virtual</span></span>                |
| ------------                         |                                      |
|   abstract bool lab.ANode.Run   (    |                                      |
| [AiBlackboard](classlab_1_1_ai_black |                                      |
| board.html){.el}                 *pa |                                      |
| rameters*,                           |                                      |
|                                      |                                      |
| IList&lt; [AiTree](classlab_1_1_ai_t |                                      |
| ree.html){.el} &gt;              *tr |                                      |
| ees*,                                |                                      |
|                                      |                                      |
| List&lt; [ATaskScript](classlab_1_1_ |                                      |
| a_task_script.html){.el} &gt;    *ta |                                      |
| sks*                                 |                                      |
|                                 )    |                                      |
|                                      |                                      |
|                                      |                                      |
|   ----------------------------- ---  |                                      |
| ------------------------------------ |                                      |
| -------------------------------- --- |                                      |
| ------------                         |                                      |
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
:   True if node succeed. Otherwise false.

Implemented in
[lab.RepeaterNode](classlab_1_1_repeater_node.html#ac1edfabd87e136fcf8eb144f14c4d86c){.el},
[lab.InverterNode](classlab_1_1_inverter_node.html#ae2cdfa768db77be8e27715cc09633733){.el},
[lab.SucceederNode](classlab_1_1_succeeder_node.html#a91d28d4ea73aa3b7c766592d02e41bd1){.el},
[lab.SelectorNode](classlab_1_1_selector_node.html#a5daa83b7fcf16b76c7ea6ab153f40363){.el},
[lab.SequenceNode](classlab_1_1_sequence_node.html#a151472675e7d80cf032be9d370dff8b5){.el},
[lab.TaskNode](classlab_1_1_task_node.html#abab3fb088c1010ba967b9334672688d7){.el},
and
[lab.TreeNode](classlab_1_1_tree_node.html#af4df3acf05fa8003db16baa4b3f7eb4f){.el}.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/ANode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [ANode](classlab_1_1_a_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
