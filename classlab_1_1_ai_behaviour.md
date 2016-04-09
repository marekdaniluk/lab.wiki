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
[List of all members](classlab_1_1_ai_behaviour-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.AiBehaviour Class Reference

</div>

</div>

</div>

<div class="contents">

Data asset with parameters and behaviour trees.
[More...](classlab_1_1_ai_behaviour.html#details)

Inherits ScriptableObject.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

bool 
[AddTree](classlab_1_1_ai_behaviour.html#a818171d5bee14938fdbf2ae5ca650498){.el}
([AiTree](classlab_1_1_ai_tree.html){.el} tree)
 
Adds new behaviour tree to this blackboard.
[More...](#a818171d5bee14938fdbf2ae5ca650498)\
 
bool 
[RemoveTree](classlab_1_1_ai_behaviour.html#a7cfc274cc7c0e206ba70262fa6c56869){.el}
([AiTree](classlab_1_1_ai_tree.html){.el} tree)
 
Removes behaviour tree from this blackboard.
[More...](#a7cfc274cc7c0e206ba70262fa6c56869)\
 
[]() Properties {#properties .groupheader}
---------------

[AiBlackboard](classlab_1_1_ai_blackboard.html){.el} 
[Blackboard](classlab_1_1_ai_behaviour.html#a8cb5dd5ec997882affd4f12eafaf9588){.el}` [get]`
 
Gets a
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
for this
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}.
[More...](#a8cb5dd5ec997882affd4f12eafaf9588)\
 
IList&lt; [AiTree](classlab_1_1_ai_tree.html){.el} &gt; 
[Trees](classlab_1_1_ai_behaviour.html#ada795856330f650b5e1fb532f02ea8a6){.el}` [get]`
 
Gets readonly list of all behaviour trees assigned to this
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}.
[More...](#ada795856330f650b5e1fb532f02ea8a6)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Data asset with parameters and behaviour trees.

[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}
collects parameters in key-value manner.
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}
is similar to Unity's Animator. It handles not only parameters, but also
bevahiour trees. Single
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}
has a blackboard and can have multiple trees.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a818171d5bee14938fdbf2ae5ca650498 .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------------ --- ------------------------------------------- -------- --- --
  bool lab.AiBehaviour.AddTree   (   [AiTree](classlab_1_1_ai_tree.html){.el}    *tree*   )   
  ------------------------------ --- ------------------------------------------- -------- --- --

</div>

<div class="memdoc">

Adds new behaviour tree to this blackboard.

Parameters

:   ------ --------------------------------------------
      tree   New behaviour tree for current blackboard.
      ------ --------------------------------------------

<!-- -->

Returns
:   True if new tree was added. Otherwise false.

</div>

</div>

[](){#a7cfc274cc7c0e206ba70262fa6c56869 .anchor}
<div class="memitem">

<div class="memproto">

  --------------------------------- --- ------------------------------------------- -------- --- --
  bool lab.AiBehaviour.RemoveTree   (   [AiTree](classlab_1_1_ai_tree.html){.el}    *tree*   )   
  --------------------------------- --- ------------------------------------------- -------- --- --

</div>

<div class="memdoc">

Removes behaviour tree from this blackboard.

Parameters

:   ------ -----------------------------------------
      tree   Tree to remove from current blackboard.
      ------ -----------------------------------------

<!-- -->

Returns
:   True if tree was removed. Otherwise false.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a8cb5dd5ec997882affd4f12eafaf9588 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
| -----------                          |                                      |
|   [AiBlackboard](classlab_1_1_ai_bla |                                      |
| ckboard.html){.el} lab.AiBehaviour.B |                                      |
| lackboard                            |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| -----------                          |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets a
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
for this
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}.

</div>

</div>

[](){#ada795856330f650b5e1fb532f02ea8a6 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
| -------                              |                                      |
|   IList&lt;[AiTree](classlab_1_1_ai_ |                                      |
| tree.html){.el}&gt; lab.AiBehaviour. |                                      |
| Trees                                |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| -------                              |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets readonly list of all behaviour trees assigned to this
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/AiBehaviour.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [AiBehaviour](classlab_1_1_ai_behaviour.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
