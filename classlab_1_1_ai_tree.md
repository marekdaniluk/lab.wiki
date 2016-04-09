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
[List of all members](classlab_1_1_ai_tree-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.AiTree Class Reference

</div>

</div>

</div>

<div class="contents">

Behaviour tree with ai logic.
[More...](classlab_1_1_ai_tree.html#details)

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

bool 
[AddNode](classlab_1_1_ai_tree.html#a68569a036ac47ebdb17c97ed10ccdfad){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Adds new node to this
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
[More...](#a68569a036ac47ebdb17c97ed10ccdfad)\
 
bool 
[RemoveNode](classlab_1_1_ai_tree.html#a82b3523fb30c9e9d9a6cb2e40cbf8ff0){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Removes node from this
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
Also removes all connections between other nodes, so it doesn't have to
be done manually. [More...](#a82b3523fb30c9e9d9a6cb2e40cbf8ff0)\
 
bool 
[ConnectNodes](classlab_1_1_ai_tree.html#accea898109c71b8d6768b9f3072b76c9){.el}
([AFlowNode](classlab_1_1_a_flow_node.html){.el} from,
[ANode](classlab_1_1_a_node.html){.el} to)
 
Creates connection between one node to another. The connection is one
one-way and tries to prevent circular to prevent infinity loops.
[More...](#accea898109c71b8d6768b9f3072b76c9)\
 
bool 
[Run](classlab_1_1_ai_tree.html#ac75cabcf3e1c62d6fc7d9f8e38196796){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this tree behaviour. [More...](#ac75cabcf3e1c62d6fc7d9f8e38196796)\
 
bool 
[DebugRun](classlab_1_1_ai_tree.html#a599299b5d096a1ed5459eb3da5a7c769){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level)
 
Runs debug this tree behaviour.
[More...](#a599299b5d096a1ed5459eb3da5a7c769)\
 
[]() Properties {#properties .groupheader}
---------------

[ANode](classlab_1_1_a_node.html){.el} 
[Root](classlab_1_1_ai_tree.html#af7fbfa4c0f8d35ccf75f737942f03f4e){.el}` [get, set]`
 
Sets/Gets root node for current
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
Only flow nodes can be root nodes.
[More...](#af7fbfa4c0f8d35ccf75f737942f03f4e)\
 
IList&lt; [ANode](classlab_1_1_a_node.html){.el} &gt; 
[Nodes](classlab_1_1_ai_tree.html#a08d9880d55a4e9cafb04ebf4b2efc417){.el}` [get]`
 
Gets readonly list of all nodes assigned to this
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
[More...](#a08d9880d55a4e9cafb04ebf4b2efc417)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Behaviour tree with ai logic.

Single ai tree that can be run.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a68569a036ac47ebdb17c97ed10ccdfad .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------- --- ----------------------------------------- -------- --- --
  bool lab.AiTree.AddNode   (   [ANode](classlab_1_1_a_node.html){.el}    *node*   )   
  ------------------------- --- ----------------------------------------- -------- --- --

</div>

<div class="memdoc">

Adds new node to this
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.

Parameters

:   ------ --------------------------------------------------------------------------------------------------
      node   A node to add to this [AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
      ------ --------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if adding node was succeed. Otherwise false.

</div>

</div>

[](){#accea898109c71b8d6768b9f3072b76c9 .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------------ --- -------------------------------------------------- ---------
  bool lab.AiTree.ConnectNodes   (   [AFlowNode](classlab_1_1_a_flow_node.html){.el}    *from*,
                                     [ANode](classlab_1_1_a_node.html){.el}             *to* 
                                 )                                                      
  ------------------------------ --- -------------------------------------------------- ---------

</div>

<div class="memdoc">

Creates connection between one node to another. The connection is one
one-way and tries to prevent circular to prevent infinity loops.

Parameters

:   ------ -------------------------------------
      from   A node that is higher in hierarchy.
      to     A node that is lower in hierarchy.
      ------ -------------------------------------

<!-- -->

Returns
:   True if connection succeed. Otherwise false.

</div>

</div>

[](){#a599299b5d096a1ed5459eb3da5a7c769 .anchor}
<div class="memitem">

<div class="memproto">

  -------------------------- --- ---------------------------------------------------------- ---------------
  bool lab.AiTree.DebugRun   (   [AiBlackboard](classlab_1_1_ai_blackboard.html){.el}       *parameters*,
                                 IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt;    *trees*,
                                 int                                                        *level* 
                             )                                                              
  -------------------------- --- ---------------------------------------------------------- ---------------

</div>

<div class="memdoc">

Runs debug this tree behaviour.

Parameters

:   ------------ ---------------------------------------------------------------------------------------------------------------------------------------------
      parameters   [AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el} with global parameters.
      trees        Readonly list with all ai trees.
      level        Level of how deep we are in this [AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
      ------------ ---------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if debug run succeed. Otherwise false.

</div>

</div>

[](){#a82b3523fb30c9e9d9a6cb2e40cbf8ff0 .anchor}
<div class="memitem">

<div class="memproto">

  ---------------------------- --- ----------------------------------------- -------- --- --
  bool lab.AiTree.RemoveNode   (   [ANode](classlab_1_1_a_node.html){.el}    *node*   )   
  ---------------------------- --- ----------------------------------------- -------- --- --

</div>

<div class="memdoc">

Removes node from this
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
Also removes all connections between other nodes, so it doesn't have to
be done manually.

Parameters

:   ------ -------------------------------------------------------------------------------------------------------
      node   A node to remove from this [AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
      ------ -------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if removing node was succeed. Otherwise false.

</div>

</div>

[](){#ac75cabcf3e1c62d6fc7d9f8e38196796 .anchor}
<div class="memitem">

<div class="memproto">

  --------------------- --- -------------------------------------------------------------------- ---------------
  bool lab.AiTree.Run   (   [AiBlackboard](classlab_1_1_ai_blackboard.html){.el}                 *parameters*,
                            IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt;              *trees*,
                            List&lt; [ATaskScript](classlab_1_1_a_task_script.html){.el} &gt;    *tasks* 
                        )                                                                        
  --------------------- --- -------------------------------------------------------------------- ---------------

</div>

<div class="memdoc">

Runs this tree behaviour.

Parameters

:   ------------ ---------------------------------------------------------------------------------------------------------------------------------------------
      parameters   [AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el} with global parameters.
      trees        Readonly list with all ai trees.
      tasks        List of task scripts to bind with task nodes.
      ------------ ---------------------------------------------------------------------------------------------------------------------------------------------

<!-- -->

Returns
:   True if tree succeed. Otherwise false.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a08d9880d55a4e9cafb04ebf4b2efc417 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
|   IList&lt;[ANode](classlab_1_1_a_no |                                      |
| de.html){.el}&gt; lab.AiTree.Nodes   |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets readonly list of all nodes assigned to this
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.

</div>

</div>

[](){#af7fbfa4c0f8d35ccf75f737942f03f4e .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ----------------------               | class="mlabel">get</span><span       |
|   [ANode](classlab_1_1_a_node.html){ | class="mlabel">set</span></span>     |
| .el} lab.AiTree.Root                 |                                      |
|   ---------------------------------- |                                      |
| ----------------------               |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Sets/Gets root node for current
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
Only flow nodes can be root nodes.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/AiTree.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [AiTree](classlab_1_1_ai_tree.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
