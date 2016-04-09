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
[List of all members](classlab_1_1_task_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.TaskNode Class Reference

</div>

</div>

</div>

<div class="contents">

Node responsible for running binded task script.
[More...](classlab_1_1_task_node.html#details)

Inherits [lab.ANode](classlab_1_1_a_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[Run](classlab_1_1_task_node.html#abab3fb088c1010ba967b9334672688d7){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#abab3fb088c1010ba967b9334672688d7)\
 
override bool 
[DebugRun](classlab_1_1_task_node.html#aa007935ec3a725a0f1ed57a1f90c44d5){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#aa007935ec3a725a0f1ed57a1f90c44d5)\
 
[]() Properties {#properties .groupheader}
---------------

int 
[TaskIndex](classlab_1_1_task_node.html#a8023ba490fe2ea35252d497eb490b149){.el}` [get, set]`
 
Sets/Gets index of task from
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}'s
tasks list to be executed. This is how tasks are binded currently.
[More...](#a8023ba490fe2ea35252d497eb490b149)\
 
string 
[Description](classlab_1_1_task_node.html#a44043d082f0aa6617ab58c43444bb020){.el}` [get, set]`
 
Sets/Gets description of current task.
[More...](#a44043d082f0aa6617ab58c43444bb020)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Node responsible for running binded task script.

[ANode](classlab_1_1_a_node.html "Base abstract class for AiTree nodes. "){.el}
represents logic of ai. TaskNodes are bridges between logic and
implementation, they execute binded tasks.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#aa007935ec3a725a0f1ed57a1f90c44d5 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --- --- ---------------------------- | class="mlabel">virtual</span></span> |
| ------------------------------ ----- |                                      |
| ----------                           |                                      |
|   override bool lab.TaskNode.DebugRu |                                      |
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
:   Debug run always returns true for
    [TaskNode](classlab_1_1_task_node.html "Node responsible for running binded task script. "){.el}.

Implements
[lab.ANode](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}.

</div>

</div>

[](){#abab3fb088c1010ba967b9334672688d7 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   -------------------------------- - | <span class="mlabels"><span          |
| -- --------------------------------- | class="mlabel">virtual</span></span> |
| -----------------------------------  |                                      |
| ---------------                      |                                      |
|   override bool lab.TaskNode.Run   ( |                                      |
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
      tasks        List of task scripts to bind with.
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

[](){#a44043d082f0aa6617ab58c43444bb020 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------  | <span class="mlabels"><span          |
|   string lab.TaskNode.Description    | class="mlabel">get</span><span       |
|   ---------------------------------  | class="mlabel">set</span></span>     |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Sets/Gets description of current task.

</div>

</div>

[](){#a8023ba490fe2ea35252d497eb490b149 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ----------------------------       | <span class="mlabels"><span          |
|   int lab.TaskNode.TaskIndex         | class="mlabel">get</span><span       |
|   ----------------------------       | class="mlabel">set</span></span>     |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Sets/Gets index of task from
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}'s
tasks list to be executed. This is how tasks are binded currently.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/TaskNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [TaskNode](classlab_1_1_task_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
