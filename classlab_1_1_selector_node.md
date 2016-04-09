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
[List of all members](classlab_1_1_selector_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.SelectorNode Class Reference

</div>

</div>

</div>

<div class="contents">

One of the most important flow nodes. If one of child nodes returns true
after run,
[SelectorNode](classlab_1_1_selector_node.html "One of the most important flow nodes. If one of child nodes returns true after run, SelectorNode also will return true. "){.el}
also will return true.
[More...](classlab_1_1_selector_node.html#details)

Inherits [lab.AFlowNode](classlab_1_1_a_flow_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

override bool 
[AddNode](classlab_1_1_selector_node.html#a309bf5cef8bba834e8d12c685452f244){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Adds new node as a child. [More...](#a309bf5cef8bba834e8d12c685452f244)\
 
override bool 
[RemoveNode](classlab_1_1_selector_node.html#ad0233c29a5f248e6eaf013b53be3d190){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Removes child node. [More...](#ad0233c29a5f248e6eaf013b53be3d190)\
 
override [ANode](classlab_1_1_a_node.html){.el} 
[GetNode](classlab_1_1_selector_node.html#a7e3b7f74af4c2045fa28c01bf82ec0af){.el}
(int i)
 
Gets child node at index. [More...](#a7e3b7f74af4c2045fa28c01bf82ec0af)\
 
override bool 
[Run](classlab_1_1_selector_node.html#a5daa83b7fcf16b76c7ea6ab153f40363){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, List&lt;
[ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; tasks)
 
Runs this node. [More...](#a5daa83b7fcf16b76c7ea6ab153f40363)\
 
override bool 
[DebugRun](classlab_1_1_selector_node.html#ace595911efa9546cebc22894bb35f6e8){.el}
([AiBlackboard](classlab_1_1_ai_blackboard.html){.el} parameters,
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; trees, int
level, int nodeIndex)
 
Runs debug this node. [More...](#ace595911efa9546cebc22894bb35f6e8)\
 
[]() Properties {#properties .groupheader}
---------------

override int 
[NodeCount](classlab_1_1_selector_node.html#a39e71d558a1646d4e8ad648d0d7ab062){.el}` [get]`
 
Gets count of child nodes.
[More...](#a39e71d558a1646d4e8ad648d0d7ab062)\
 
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

One of the most important flow nodes. If one of child nodes returns true
after run,
[SelectorNode](classlab_1_1_selector_node.html "One of the most important flow nodes. If one of child nodes returns true after run, SelectorNode also will return true. "){.el}
also will return true.

[SelectorNode](classlab_1_1_selector_node.html "One of the most important flow nodes. If one of child nodes returns true after run, SelectorNode also will return true. "){.el}
aggregates child nodes and runs them from first to last. It stops
running after first child node run result that is true, that means not
all child nodes must be invoked. If all child nodes returns false, this
node will also return false as a run result.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a309bf5cef8bba834e8d12c685452f244 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------ --- ------------------------- | class="mlabel">virtual</span></span> |
| ---------------- -------- --- --     |                                      |
|   override bool lab.SelectorNode.Add |                                      |
| Node   (   [ANode](classlab_1_1_a_no |                                      |
| de.html){.el}    *node*   )          |                                      |
|   ---------------------------------- |                                      |
| ------ --- ------------------------- |                                      |
| ---------------- -------- --- --     |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Adds new node as a child.

Parameters

:   ------ ----------------------------
      node   Node to be added as child.
      ------ ----------------------------

<!-- -->

Returns
:   True if adding succeed. Otherwise false.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#aaff6ccc127afe84e55965b4c66f15a83){.el}.

</div>

</div>

[](){#ace595911efa9546cebc22894bb35f6e8 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------- --- ------------------------ | class="mlabel">virtual</span></span> |
| ---------------------------------- - |                                      |
| --------------                       |                                      |
|   override bool lab.SelectorNode.Deb |                                      |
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
:   True if debug run succeed. Otherwise false.

Implements
[lab.ANode](classlab_1_1_a_node.html#a5977a3529a5c36be622fc2c1159e15b0){.el}.

</div>

</div>

[](){#a7e3b7f74af4c2045fa28c01bf82ec0af .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">virtual</span></span> |
| ---- --- ------ ----- --- --         |                                      |
|   override [ANode](classlab_1_1_a_no |                                      |
| de.html){.el} lab.SelectorNode.GetNo |                                      |
| de   (   int    *i*   )              |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---- --- ------ ----- --- --         |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets child node at index.

Parameters

:   --- -----------------------------
      i   Index of child node to get.
      --- -----------------------------

<!-- -->

Returns
:   Child node under i index.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#ac2876f32dafb3bb9b9d2a75e02f6d06e){.el}.

</div>

</div>

[](){#ad0233c29a5f248e6eaf013b53be3d190 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --------- --- ---------------------- | class="mlabel">virtual</span></span> |
| ------------------- -------- --- --  |                                      |
|   override bool lab.SelectorNode.Rem |                                      |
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

:   ------ -----------------------
      node   Child node to remove.
      ------ -----------------------

<!-- -->

Returns
:   True if removing succeed. Otherwise false.

Implements
[lab.AFlowNode](classlab_1_1_a_flow_node.html#a0b57d07d96682e5ca6dd632be4036e3e){.el}.

</div>

</div>

[](){#a5daa83b7fcf16b76c7ea6ab153f40363 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -- --- ----------------------------- | class="mlabel">virtual</span></span> |
| ------------------------------------ |                                      |
| --- ---------------                  |                                      |
|   override bool lab.SelectorNode.Run |                                      |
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
:   True if at least one child node succeed. Otherwise false.

Implements
[lab.ANode](classlab_1_1_a_node.html#a31c58f2be597a8b3c0b4ee7beba5bde9){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a39e71d558a1646d4e8ad648d0d7ab062 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -------                              | class="mlabel">get</span></span>     |
|   override int lab.SelectorNode.Node |                                      |
| Count                                |                                      |
|   ---------------------------------- |                                      |
| -------                              |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets count of child nodes.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Flow Nodes/SelectorNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [SelectorNode](classlab_1_1_selector_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
