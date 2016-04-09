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
[List of all members](classlab_1_1_repeater_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.RepeaterNode Class Reference

</div>

</div>

</div>

<div class="contents">

Flow node that always repeats running child node.
[More...](classlab_1_1_repeater_node.html#details)

Inherits [lab.AFlowNode](classlab_1_1_a_flow_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[AddNode](classlab_1_1_repeater_node.html#a2861d943c15483915928221c87d2d2a4){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Adds new node as child. There can be only one child for
[RepeaterNode](classlab_1_1_repeater_node.html "Flow node that always repeats running child node. "){.el},
so child will be overriden.
[More...](#a2861d943c15483915928221c87d2d2a4)\
 
override bool 
[RemoveNode](classlab_1_1_repeater_node.html#aa81d52935b8f680e01067094377fb09d){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Removes child node. [More...](#aa81d52935b8f680e01067094377fb09d)\
 
override [ANode](classlab_1_1_a_node.html){.el} 
[GetNode](classlab_1_1_repeater_node.html#a3c11890b2c59a91d9a266eca3410a51a){.el}
(int i)
 
Gets child node. [More...](#a3c11890b2c59a91d9a266eca3410a51a)\
 
override bool 
[Run](classlab_1_1_repeater_node.html#ac1edfabd87e136fcf8eb144f14c4d86c){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#ac1edfabd87e136fcf8eb144f14c4d86c)\
 
override bool 
[DebugRun](classlab_1_1_repeater_node.html#af43e6636aee43a98309e8a789d403b0d){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#af43e6636aee43a98309e8a789d403b0d)\
 
[]() Properties {#properties .groupheader}
---------------

override int 
[NodeCount](classlab_1_1_repeater_node.html#a9aced8d113fcc7707dab2d9e9a955a2f){.el}` [get]`
 
Gets count of child nodes.
[RepeaterNode](classlab_1_1_repeater_node.html "Flow node that always repeats running child node. "){.el}
can give only two values, 0 or 1.
[More...](#a9aced8d113fcc7707dab2d9e9a955a2f)\
 
int 
[Repeat](classlab_1_1_repeater_node.html#a1da509ce7268b0dbd5d5efc27d993b4a){.el}` [get, set]`
 
Gets/Sets number of repeats.
[More...](#a1da509ce7268b0dbd5d5efc27d993b4a)\
 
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

Flow node that always repeats running child node.

Another
[AFlowNode](classlab_1_1_a_flow_node.html "Abstract, base class for flow nodes. "){.el}
that has only one child.
[RepeaterNode](classlab_1_1_repeater_node.html "Flow node that always repeats running child node. "){.el}
repeats invoking child node and at the end always returns true as the
result of run.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a2861d943c15483915928221c87d2d2a4 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------ --- ------------------------- | class="mlabel">virtual</span></span> |
| ---------------- -------- --- --     |                                      |
|   override bool lab.RepeaterNode.Add |                                      |
| Node   (   [ANode](classlab_1_1_a_no |                                      |
| de.html){.el}    *node*   )          |                                      |
|   ---------------------------------- |                                      |
| ------ --- ------------------------- |                                      |
| ---------------- -------- --- --     |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Adds new node as child. There can be only one child for
[RepeaterNode](classlab_1_1_repeater_node.html "Flow node that always repeats running child node. "){.el},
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

[](){#af43e6636aee43a98309e8a789d403b0d .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------- --- ------------------------ | class="mlabel">virtual</span></span> |
| ---------------------------------- - |                                      |
| --------------                       |                                      |
|   override bool lab.RepeaterNode.Deb |                                      |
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
:   Always returns true.

Implements
[lab.ANode](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}.

</div>

</div>

[](){#a3c11890b2c59a91d9a266eca3410a51a .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">virtual</span></span> |
| ---- --- ------ ----- --- --         |                                      |
|   override [ANode](classlab_1_1_a_no |                                      |
| de.html){.el} lab.RepeaterNode.GetNo |                                      |
| de   (   int    *i*   )              |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---- --- ------ ----- --- --         |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets child node.

Parameters

:   --- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      i   Index of child node to get. [RepeaterNode](classlab_1_1_repeater_node.html "Flow node that always repeats running child node. "){.el} has one child node, so only 0 will work.
      --- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   Child node if i was 0 and child node was attached. Otherwise null.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#ac2876f32dafb3bb9b9d2a75e02f6d06e){.el}.

</div>

</div>

[](){#aa81d52935b8f680e01067094377fb09d .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --------- --- ---------------------- | class="mlabel">virtual</span></span> |
| ------------------- -------- --- --  |                                      |
|   override bool lab.RepeaterNode.Rem |                                      |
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

[](){#ac1edfabd87e136fcf8eb144f14c4d86c .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -- --- ----------------------------- | class="mlabel">virtual</span></span> |
| ------------------------------------ |                                      |
| --- ---------------                  |                                      |
|   override bool lab.RepeaterNode.Run |                                      |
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
:   Always returns true.

Implements
[lab.ANode](classlab_1_1_a_node.html#a31c58f2be597a8b3c0b4ee7beba5bde9){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a9aced8d113fcc7707dab2d9e9a955a2f .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -------                              | class="mlabel">get</span></span>     |
|   override int lab.RepeaterNode.Node |                                      |
| Count                                |                                      |
|   ---------------------------------- |                                      |
| -------                              |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets count of child nodes.
[RepeaterNode](classlab_1_1_repeater_node.html "Flow node that always repeats running child node. "){.el}
can give only two values, 0 or 1.

</div>

</div>

[](){#a1da509ce7268b0dbd5d5efc27d993b4a .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   -----------------------------      | <span class="mlabels"><span          |
|   int lab.RepeaterNode.Repeat        | class="mlabel">get</span><span       |
|   -----------------------------      | class="mlabel">set</span></span>     |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets/Sets number of repeats.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Flow Nodes/RepeaterNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [RepeaterNode](classlab_1_1_repeater_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
