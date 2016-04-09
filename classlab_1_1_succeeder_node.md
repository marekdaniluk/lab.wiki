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
[List of all members](classlab_1_1_succeeder_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.SucceederNode Class Reference

</div>

</div>

</div>

<div class="contents">

Flow node that always returns success from run.
[More...](classlab_1_1_succeeder_node.html#details)

Inherits [lab.AFlowNode](classlab_1_1_a_flow_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[AddNode](classlab_1_1_succeeder_node.html#ae3e8135a0e17b7e0417f271d77792a34){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Adds new node as child. There can be only one child for
[SucceederNode](classlab_1_1_succeeder_node.html "Flow node that always returns success from run. "){.el},
so child will be overriden.
[More...](#ae3e8135a0e17b7e0417f271d77792a34)\
 
override bool 
[RemoveNode](classlab_1_1_succeeder_node.html#a06ed06ecdd7e317f93d37d89d186d8af){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Removes child node. [More...](#a06ed06ecdd7e317f93d37d89d186d8af)\
 
override [ANode](classlab_1_1_a_node.html){.el} 
[GetNode](classlab_1_1_succeeder_node.html#a1043312e35989553807a6ad4390c550e){.el}
(int i)
 
Gets child node. [More...](#a1043312e35989553807a6ad4390c550e)\
 
override bool 
[Run](classlab_1_1_succeeder_node.html#a91d28d4ea73aa3b7c766592d02e41bd1){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#a91d28d4ea73aa3b7c766592d02e41bd1)\
 
override bool 
[DebugRun](classlab_1_1_succeeder_node.html#a930af9cf6f9cb3cb9dde186151a0a5a7){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#a930af9cf6f9cb3cb9dde186151a0a5a7)\
 
[]() Properties {#properties .groupheader}
---------------

override int 
[NodeCount](classlab_1_1_succeeder_node.html#a28959191d191e8eaa1b1a9f07d0c5ee6){.el}` [get]`
 
Gets count of child nodes.
[SucceederNode](classlab_1_1_succeeder_node.html "Flow node that always returns success from run. "){.el}
can give only two values, 0 or 1.
[More...](#a28959191d191e8eaa1b1a9f07d0c5ee6)\
 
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

Flow node that always returns success from run.

[SucceederNode](classlab_1_1_succeeder_node.html "Flow node that always returns success from run. "){.el}
is similar to
[InverterNode](classlab_1_1_inverter_node.html "Flow node that inverts result from run. "){.el}.
It has only one child node. It runs child node and does not check its
result, it always returns success.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#ae3e8135a0e17b7e0417f271d77792a34 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------- --- ------------------------ | class="mlabel">virtual</span></span> |
| ----------------- -------- --- --    |                                      |
|   override bool lab.SucceederNode.Ad |                                      |
| dNode   (   [ANode](classlab_1_1_a_n |                                      |
| ode.html){.el}    *node*   )         |                                      |
|   ---------------------------------- |                                      |
| ------- --- ------------------------ |                                      |
| ----------------- -------- --- --    |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Adds new node as child. There can be only one child for
[SucceederNode](classlab_1_1_succeeder_node.html "Flow node that always returns success from run. "){.el},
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

[](){#a930af9cf6f9cb3cb9dde186151a0a5a7 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -------- --- ----------------------- | class="mlabel">virtual</span></span> |
| -----------------------------------  |                                      |
| ---------------                      |                                      |
|   override bool lab.SucceederNode.De |                                      |
| bugRun   (   [AiBlackboard](classlab |                                      |
| _1_1_ai_blackboard.html){.el}        |                                      |
| *parameters*,                        |                                      |
|                                      |                                      |
|              IList&lt; [AiTree](clas |                                      |
| slab_1_1_ai_tree.html){.el} &gt;     |                                      |
| *trees*,                             |                                      |
|                                      |                                      |
|              int                     |                                      |
|                                      |                                      |
| *level*,                             |                                      |
|                                      |                                      |
|              int                     |                                      |
|                                      |                                      |
| *nodeIndex*                          |                                      |
|                                      |                                      |
|          )                           |                                      |
|                                      |                                      |
|   ---------------------------------- |                                      |
| -------- --- ----------------------- |                                      |
| -----------------------------------  |                                      |
| ---------------                      |                                      |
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
:   Always returns true.

Implements
[lab.ANode](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}.

</div>

</div>

[](){#a1043312e35989553807a6ad4390c550e .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">virtual</span></span> |
| ----- --- ------ ----- --- --        |                                      |
|   override [ANode](classlab_1_1_a_no |                                      |
| de.html){.el} lab.SucceederNode.GetN |                                      |
| ode   (   int    *i*   )             |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ----- --- ------ ----- --- --        |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets child node.

Parameters

:   --- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      i   Index of child node to get. [SucceederNode](classlab_1_1_succeeder_node.html "Flow node that always returns success from run. "){.el} has one child node, so only 0 will work.
      --- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   Child node if i was 0 and child node was attached. Otherwise null.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#ac2876f32dafb3bb9b9d2a75e02f6d06e){.el}.

</div>

</div>

[](){#a06ed06ecdd7e317f93d37d89d186d8af .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ---------- --- --------------------- | class="mlabel">virtual</span></span> |
| -------------------- -------- --- -- |                                      |
|   override bool lab.SucceederNode.Re |                                      |
| moveNode   (   [ANode](classlab_1_1_ |                                      |
| a_node.html){.el}    *node*   )      |                                      |
|   ---------------------------------- |                                      |
| ---------- --- --------------------- |                                      |
| -------------------- -------- --- -- |                                      |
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

[](){#a91d28d4ea73aa3b7c766592d02e41bd1 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --- --- ---------------------------- | class="mlabel">virtual</span></span> |
| ------------------------------------ |                                      |
| ---- ---------------                 |                                      |
|   override bool lab.SucceederNode.Ru |                                      |
| n   (   [AiBlackboard](classlab_1_1_ |                                      |
| ai_blackboard.html){.el}             |                                      |
|      *parameters*,                   |                                      |
|                                      |                                      |
|         IList&lt; [AiTree](classlab_ |                                      |
| 1_1_ai_tree.html){.el} &gt;          |                                      |
|      *trees*,                        |                                      |
|                                      |                                      |
|         List&lt; [ATaskScript](class |                                      |
| lab_1_1_a_task_script.html){.el} &gt |                                      |
| ;    *tasks*                         |                                      |
|                                      |                                      |
|     )                                |                                      |
|                                      |                                      |
|                                      |                                      |
|   ---------------------------------- |                                      |
| --- --- ---------------------------- |                                      |
| ------------------------------------ |                                      |
| ---- ---------------                 |                                      |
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
:   Always returns true.

Implements
[lab.ANode](classlab_1_1_a_node.html#a31c58f2be597a8b3c0b4ee7beba5bde9){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a28959191d191e8eaa1b1a9f07d0c5ee6 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --------                             | class="mlabel">get</span></span>     |
|   override int lab.SucceederNode.Nod |                                      |
| eCount                               |                                      |
|   ---------------------------------- |                                      |
| --------                             |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets count of child nodes.
[SucceederNode](classlab_1_1_succeeder_node.html "Flow node that always returns success from run. "){.el}
can give only two values, 0 or 1.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Flow Nodes/SucceederNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [SucceederNode](classlab_1_1_succeeder_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
