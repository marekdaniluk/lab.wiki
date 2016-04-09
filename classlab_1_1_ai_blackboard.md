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
[List of all members](classlab_1_1_ai_blackboard-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.AiBlackboard Class Reference

</div>

</div>

</div>

<div class="contents">

[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
with global information for current behaviour.
[More...](classlab_1_1_ai_blackboard.html#details)

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

[AiBlackboard](classlab_1_1_ai_blackboard.html){.el} 
[Clone](classlab_1_1_ai_blackboard.html#a156c17adae7092bc7477a875010731c7){.el}
()
 
Creates a copy of this object.
[More...](#a156c17adae7092bc7477a875010731c7)\
 
[]() Properties {#properties .groupheader}
---------------

[IntParameter](classlab_1_1_int_parameter.html){.el} 
[IntParameters](classlab_1_1_ai_blackboard.html#a4700eb87a33bba10384456cc957078ce){.el}` [get]`
 
Gets int parameters. [More...](#a4700eb87a33bba10384456cc957078ce)\
 
[FloatParameter](classlab_1_1_float_parameter.html){.el} 
[FloatParameters](classlab_1_1_ai_blackboard.html#a0941b88c0286a5291fa65ddb60a94cb1){.el}` [get]`
 
Gets float parameters. [More...](#a0941b88c0286a5291fa65ddb60a94cb1)\
 
[BoolParameter](classlab_1_1_bool_parameter.html){.el} 
[BoolParameters](classlab_1_1_ai_blackboard.html#a635ec807ea7696cea8b6b15d13b61ee2){.el}` [get]`
 
Gets bool parameters. [More...](#a635ec807ea7696cea8b6b15d13b61ee2)\
 
[StringParameter](classlab_1_1_string_parameter.html){.el} 
[StringParameters](classlab_1_1_ai_blackboard.html#a5f91dd1f0d0acf48b9e1a69679897312){.el}` [get]`
 
Gets string parameters. [More...](#a5f91dd1f0d0acf48b9e1a69679897312)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
with global information for current behaviour.

[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
keeps global information values to help making decisions to bevahiour
trees.
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
supports four types (int, float, bool and string) of parameters. Values
can be written or read to cache some more complicated calculation.

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a156c17adae7092bc7477a875010731c7 .anchor}
<div class="memitem">

<div class="memproto">

  ----------------------------------------------------------------------------- --- -- --- --
  [AiBlackboard](classlab_1_1_ai_blackboard.html){.el} lab.AiBlackboard.Clone   (      )   
  ----------------------------------------------------------------------------- --- -- --- --

</div>

<div class="memdoc">

Creates a copy of this object.

Returns
:   Deep copy of
    [AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}.

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#a635ec807ea7696cea8b6b15d13b61ee2 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
| ------------------                   |                                      |
|   [BoolParameter](classlab_1_1_bool_ |                                      |
| parameter.html){.el} lab.AiBlackboar |                                      |
| d.BoolParameters                     |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ------------------                   |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets bool parameters.

</div>

</div>

[](){#a0941b88c0286a5291fa65ddb60a94cb1 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
| ---------------------                |                                      |
|   [FloatParameter](classlab_1_1_floa |                                      |
| t_parameter.html){.el} lab.AiBlackbo |                                      |
| ard.FloatParameters                  |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---------------------                |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets float parameters.

</div>

</div>

[](){#a4700eb87a33bba10384456cc957078ce .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
| ---------------                      |                                      |
|   [IntParameter](classlab_1_1_int_pa |                                      |
| rameter.html){.el} lab.AiBlackboard. |                                      |
| IntParameters                        |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---------------                      |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets int parameters.

</div>

</div>

[](){#a5f91dd1f0d0acf48b9e1a69679897312 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span></span>     |
| ------------------------             |                                      |
|   [StringParameter](classlab_1_1_str |                                      |
| ing_parameter.html){.el} lab.AiBlack |                                      |
| board.StringParameters               |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ------------------------             |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets string parameters.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/AiBlackboard.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [AiBlackboard](classlab_1_1_ai_blackboard.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
