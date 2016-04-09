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
members](classlab_1_1_bool_parameter-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.BoolParameter Class Reference

</div>

</div>

</div>

<div class="contents">

Serializable bool parameter.
[More...](classlab_1_1_bool_parameter.html#details)

Inherits [lab.ASerializableParameter&lt; string, bool
&gt;](classlab_1_1_a_serializable_parameter.html){.el}.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

 
[BoolParameter](classlab_1_1_bool_parameter.html#a3da88cff6c3b81979bcc516ed9feaef0){.el}
()
 
Default constructor. [More...](#a3da88cff6c3b81979bcc516ed9feaef0)\
 
 
[BoolParameter](classlab_1_1_bool_parameter.html#a8d378da63a8729a6e5793345d3e3edb8){.el}
([BoolParameter](classlab_1_1_bool_parameter.html){.el} boolParameter)
 
Copy constructor. [More...](#a8d378da63a8729a6e5793345d3e3edb8)\
 
![-](closed.png) Public Member Functions inherited from
[lab.ASerializableParameter&lt; string, bool
&gt;](classlab_1_1_a_serializable_parameter.html){.el}
 
[ASerializableParameter](classlab_1_1_a_serializable_parameter.html#ac75dd8333de2e64f25e8947710564593){.el}
()
 
Default constructor. [More...](#ac75dd8333de2e64f25e8947710564593)\
 
 
[ASerializableParameter](classlab_1_1_a_serializable_parameter.html#ac25c48b726b6b200b4ec9857dff54f6d){.el}
([ASerializableParameter](classlab_1_1_a_serializable_parameter.html){.el}&lt;
TKey, TValue &gt; asp)
 
Copy constructor. [More...](#ac25c48b726b6b200b4ec9857dff54f6d)\
 
void 
[OnBeforeSerialize](classlab_1_1_a_serializable_parameter.html#a248616393531af5e88ef635993d7ad86){.el}
()
 
Method to receive a callback before Unity serializes your object.
[More...](#a248616393531af5e88ef635993d7ad86)\
 
void 
[OnAfterDeserialize](classlab_1_1_a_serializable_parameter.html#ab850c0fb8ad2a0615c3aef85d95ff5cd){.el}
()
 
Method to receive a callback after Unity de-serializes your object.
[More...](#ab850c0fb8ad2a0615c3aef85d95ff5cd)\
 
[]() Additional Inherited Members {#additional-inherited-members .groupheader}
---------------------------------

![-](closed.png) Protected Attributes inherited from
[lab.ASerializableParameter&lt; string, bool
&gt;](classlab_1_1_a_serializable_parameter.html){.el}
[](){#ad23d468956e77fd6dfee8e8f1cd1be7c .anchor} List&lt; TKey &gt; 
**\_keys**
 
[](){#ad232b6171b6a9d3f6e990049d3cedb94 .anchor} List&lt; TValue &gt; 
**\_values**
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Serializable bool parameter.

This weird solution of inheriting from generic class is to avoid boiler
code of serialization different types of parameters, because Unity does
not serialize dictinaries.

</div>

Constructor & Destructor Documentation {#constructor-destructor-documentation .groupheader}
--------------------------------------

[](){#a3da88cff6c3b81979bcc516ed9feaef0 .anchor}
<div class="memitem">

<div class="memproto">

  --------------------------------- --- -- --- --
  lab.BoolParameter.BoolParameter   (      )   
  --------------------------------- --- -- --- --

</div>

<div class="memdoc">

Default constructor.

</div>

</div>

[](){#a8d378da63a8729a6e5793345d3e3edb8 .anchor}
<div class="memitem">

<div class="memproto">

  --------------------------------- --- --------------------------------------------------------- ----------------- --- --
  lab.BoolParameter.BoolParameter   (   [BoolParameter](classlab_1_1_bool_parameter.html){.el}    *boolParameter*   )   
  --------------------------------- --- --------------------------------------------------------- ----------------- --- --

</div>

<div class="memdoc">

Copy constructor.

Parameters

:   --------------- --------------------------------
      boolParameter   Serializable parameter to copy
      --------------- --------------------------------

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/Parameters/BoolParameter.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [BoolParameter](classlab_1_1_bool_parameter.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
