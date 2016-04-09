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
members](classlab_1_1_serializable_parameter-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.SerializableParameter&lt; TKey, TValue &gt; Class Template Reference

</div>

</div>

</div>

<div class="contents">

Generic class for dictionary serialization.
[More...](classlab_1_1_serializable_parameter.html#details)

Inherits Dictionary&lt; TKey, TValue &gt;, and
ISerializationCallbackReceiver.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

void 
[OnBeforeSerialize](classlab_1_1_serializable_parameter.html#a9f951b7322bf62c99cbe2d010a54fbfb){.el}
()
 
Implement this method to receive a callback before Unity serializes your
object. [More...](#a9f951b7322bf62c99cbe2d010a54fbfb)\
 
void 
[OnAfterDeserialize](classlab_1_1_serializable_parameter.html#aa01c86e8b857585cf3cb562138e455cb){.el}
()
 
Implement this method to receive a callback after Unity de-serializes
your object. [More...](#aa01c86e8b857585cf3cb562138e455cb)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Generic class for dictionary serialization.

Unity cannot serialize dictionaries, so
[SerializableParameter](classlab_1_1_serializable_parameter.html "Generic class for dictionary serialization. "){.el}
implements ISerializationCallbackReceiver. This gives possibility of
custom serialization. However, this solition does not work with generic
types, so we need to inherit from
[SerializableParameter](classlab_1_1_serializable_parameter.html "Generic class for dictionary serialization. "){.el}.

Template Parameters

:   -------- ------------
      TKey     Key type
      TValue   Value type
      -------- ------------

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#aa01c86e8b857585cf3cb562138e455cb .anchor}
<div class="memitem">

<div class="memproto">

  -------------------------------------------------------------------------------------------------------------------------- --- -- --- --
  void [lab.SerializableParameter](classlab_1_1_serializable_parameter.html){.el}&lt; TKey, TValue &gt;.OnAfterDeserialize   (      )   
  -------------------------------------------------------------------------------------------------------------------------- --- -- --- --

</div>

<div class="memdoc">

Implement this method to receive a callback after Unity de-serializes
your object.

</div>

</div>

[](){#a9f951b7322bf62c99cbe2d010a54fbfb .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------------------------------------------------------------------------------------------------------- --- -- --- --
  void [lab.SerializableParameter](classlab_1_1_serializable_parameter.html){.el}&lt; TKey, TValue &gt;.OnBeforeSerialize   (      )   
  ------------------------------------------------------------------------------------------------------------------------- --- -- --- --

</div>

<div class="memdoc">

Implement this method to receive a callback before Unity serializes your
object.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   Parameters/SerializableParameter.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [SerializableParameter](classlab_1_1_serializable_parameter.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
