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
[List of all members](classlab_1_1_tree_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.TreeNode Class Reference

</div>

</div>

</div>

<div class="contents">

Node that gives possibility to run other
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
[More...](classlab_1_1_tree_node.html#details)

Inherits [lab.ANode](classlab_1_1_a_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[Run](classlab_1_1_tree_node.html#af4df3acf05fa8003db16baa4b3f7eb4f){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#af4df3acf05fa8003db16baa4b3f7eb4f)\
 
override bool 
[DebugRun](classlab_1_1_tree_node.html#a845b3c7a6c76924223219438e4a51274){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#a845b3c7a6c76924223219438e4a51274)\
 
[]() Properties {#properties .groupheader}
---------------

int 
[TreeIndex](classlab_1_1_tree_node.html#ae4feb6134f220fefbdfed7619e5f8be2){.el}` [get, set]`
 
Sets/Gets index of
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
to run. [More...](#ae4feb6134f220fefbdfed7619e5f8be2)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Node that gives possibility to run other
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.

[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}
is a container for many trees, it is possible to have multiple trees for
one behaviour and run them in different circumstances.
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
gives another oppotrunity, to make
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
more readable by dividing them on smaller chunks and running by this
node.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a845b3c7a6c76924223219438e4a51274 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --- --- ---------------------------- | class="mlabel">virtual</span></span> |
| ------------------------------ ----- |                                      |
| ----------                           |                                      |
|   override bool lab.TreeNode.DebugRu |                                      |
| n   (   [AiBlackboard](classlab_1_1_ |                                      |
| ai_blackboard.html){.el}       *para |                                      |
| meters*,                             |                                      |
|                                      |                                      |
|         IList&lt; [AiTree](classlab_ |                                      |
| 1_1_ai_tree.html){.el} &gt;    *tree |                                      |
| s*,                                  |                                      |
|                                      |                                      |
|         int                          |                                      |
|                                *leve |                                      |
| l*,                                  |                                      |
|                                      |                                      |
|         int                          |                                      |
|                                *node |                                      |
| Index*                               |                                      |
|                                      |                                      |
|     )                                |                                      |
|                                      |                                      |
|   ---------------------------------- |                                      |
| --- --- ---------------------------- |                                      |
| ------------------------------ ----- |                                      |
| ----------                           |                                      |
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

Implements
[lab.ANode](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}.

</div>

</div>

[](){#af4df3acf05fa8003db16baa4b3f7eb4f .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   -------------------------------- - | <span class="mlabels"><span          |
| -- --------------------------------- | class="mlabel">virtual</span></span> |
| -----------------------------------  |                                      |
| ---------------                      |                                      |
|   override bool lab.TreeNode.Run   ( |                                      |
|    [AiBlackboard](classlab_1_1_ai_bl |                                      |
| ackboard.html){.el}                  |                                      |
| *parameters*,                        |                                      |
|                                      |                                      |
|    IList&lt; [AiTree](classlab_1_1_a |                                      |
| i_tree.html){.el} &gt;               |                                      |
| *trees*,                             |                                      |
|                                      |                                      |
|    List&lt; [ATaskScript](classlab_1 |                                      |
| _1_a_task_script.html){.el} &gt;     |                                      |
| *tasks*                              |                                      |
|                                    ) |                                      |
|                                      |                                      |
|                                      |                                      |
|   -------------------------------- - |                                      |
| -- --------------------------------- |                                      |
| -----------------------------------  |                                      |
| ---------------                      |                                      |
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

Implements
[lab.ANode](classlab_1_1_a_node.html#a31c58f2be597a8b3c0b4ee7beba5bde9){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#ae4feb6134f220fefbdfed7619e5f8be2 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ----------------------------       | <span class="mlabels"><span          |
|   int lab.TreeNode.TreeIndex         | class="mlabel">get</span><span       |
|   ----------------------------       | class="mlabel">set</span></span>     |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Sets/Gets index of
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
to run.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/TreeNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [TreeNode](classlab_1_1_tree_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
