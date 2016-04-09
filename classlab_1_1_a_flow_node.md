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
[List of all members](classlab_1_1_a_flow_node-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.AFlowNode Class Reference<span class="mlabels"><span
class="mlabel">abstract</span></span>

</div>

</div>

</div>

<div class="contents">

Abstract, base class for flow nodes.
[More...](classlab_1_1_a_flow_node.html#details)

Inherits [lab.ANode](classlab_1_1_a_node.html){.el}.

Inherited by [lab.InverterNode](classlab_1_1_inverter_node.html){.el},
[lab.RepeaterNode](classlab_1_1_repeater_node.html){.el},
[lab.SelectorNode](classlab_1_1_selector_node.html){.el},
[lab.SequenceNode](classlab_1_1_sequence_node.html){.el}, and
[lab.SucceederNode](classlab_1_1_succeeder_node.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

abstract bool 
[AddNode](classlab_1_1_a_flow_node.html#aaff6ccc127afe84e55965b4c66f15a83){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Adds new node as a child. [More...](#aaff6ccc127afe84e55965b4c66f15a83)\
 
abstract bool 
[RemoveNode](classlab_1_1_a_flow_node.html#a0b57d07d96682e5ca6dd632be4036e3e){.el}
([ANode](classlab_1_1_a_node.html){.el} node)
 
Removes child node. [More...](#a0b57d07d96682e5ca6dd632be4036e3e)\
 
abstract [ANode](classlab_1_1_a_node.html){.el} 
[GetNode](classlab_1_1_a_flow_node.html#ac2876f32dafb3bb9b9d2a75e02f6d06e){.el}
(int i)
 
Gets child node at index. [More...](#ac2876f32dafb3bb9b9d2a75e02f6d06e)\
 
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
 
[]() Properties {#properties .groupheader}
---------------

abstract int 
[NodeCount](classlab_1_1_a_flow_node.html#a339222427d7893c73ab65df8bbf4bc2a){.el}` [get]`
 
Gets count of child nodes.
[More...](#a339222427d7893c73ab65df8bbf4bc2a)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Abstract, base class for flow nodes.

[AFlowNode](classlab_1_1_a_flow_node.html "Abstract, base class for flow nodes. "){.el}
is a type of
[ANode](classlab_1_1_a_node.html "Base abstract class for AiTree nodes. "){.el}
that composites other nodes. That means, only
[AFlowNode](classlab_1_1_a_flow_node.html "Abstract, base class for flow nodes. "){.el}
can be a root (first node) in
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#aaff6ccc127afe84e55965b4c66f15a83 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| --- --- ---------------------------- | class="mlabel">pure                  |
| ------------- -------- --- --        | virtual</span></span>                |
|   abstract bool lab.AFlowNode.AddNod |                                      |
| e   (   [ANode](classlab_1_1_a_node. |                                      |
| html){.el}    *node*   )             |                                      |
|   ---------------------------------- |                                      |
| --- --- ---------------------------- |                                      |
| ------------- -------- --- --        |                                      |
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

Implemented in
[lab.RepeaterNode](classlab_1_1_repeater_node.html#a2861d943c15483915928221c87d2d2a4){.el},
[lab.SelectorNode](classlab_1_1_selector_node.html#a309bf5cef8bba834e8d12c685452f244){.el},
[lab.SequenceNode](classlab_1_1_sequence_node.html#a9b2c8570c0a9293471029a4ed99617bf){.el},
[lab.InverterNode](classlab_1_1_inverter_node.html#afa15110dbfb92b8e22c0f77fc24f3946){.el},
and
[lab.SucceederNode](classlab_1_1_succeeder_node.html#ae3e8135a0e17b7e0417f271d77792a34){.el}.

</div>

</div>

[](){#ac2876f32dafb3bb9b9d2a75e02f6d06e .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">pure                  |
| - --- ------ ----- --- --            | virtual</span></span>                |
|   abstract [ANode](classlab_1_1_a_no |                                      |
| de.html){.el} lab.AFlowNode.GetNode  |                                      |
|   (   int    *i*   )                 |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| - --- ------ ----- --- --            |                                      |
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

Implemented in
[lab.RepeaterNode](classlab_1_1_repeater_node.html#a3c11890b2c59a91d9a266eca3410a51a){.el},
[lab.InverterNode](classlab_1_1_inverter_node.html#a7b2e2f03fec6d8a7475f40dbbb31db65){.el},
[lab.SelectorNode](classlab_1_1_selector_node.html#a7e3b7f74af4c2045fa28c01bf82ec0af){.el},
[lab.SequenceNode](classlab_1_1_sequence_node.html#a2dcf1fec4c28262fffcf8c532e36737f){.el},
and
[lab.SucceederNode](classlab_1_1_succeeder_node.html#a1043312e35989553807a6ad4390c550e){.el}.

</div>

</div>

[](){#a0b57d07d96682e5ca6dd632be4036e3e .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------ --- ------------------------- | class="mlabel">pure                  |
| ---------------- -------- --- --     | virtual</span></span>                |
|   abstract bool lab.AFlowNode.Remove |                                      |
| Node   (   [ANode](classlab_1_1_a_no |                                      |
| de.html){.el}    *node*   )          |                                      |
|   ---------------------------------- |                                      |
| ------ --- ------------------------- |                                      |
| ---------------- -------- --- --     |                                      |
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

Implemented in
[lab.SelectorNode](classlab_1_1_selector_node.html#ad0233c29a5f248e6eaf013b53be3d190){.el},
[lab.SequenceNode](classlab_1_1_sequence_node.html#a379f46942a70f7a62fa8f5df559b1800){.el},
[lab.RepeaterNode](classlab_1_1_repeater_node.html#aa81d52935b8f680e01067094377fb09d){.el},
[lab.InverterNode](classlab_1_1_inverter_node.html#ad8c5e41869ded9d61af4f7c208b8ae5f){.el},
and
[lab.SucceederNode](classlab_1_1_succeeder_node.html#a06ed06ecdd7e317f93d37d89d186d8af){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a339222427d7893c73ab65df8bbf4bc2a .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ----                                 | class="mlabel">get</span></span>     |
|   abstract int lab.AFlowNode.NodeCou |                                      |
| nt                                   |                                      |
|   ---------------------------------- |                                      |
| ----                                 |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets count of child nodes.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Nodes/Flow Nodes/AFlowNode.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [AFlowNode](classlab_1_1_a_flow_node.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
