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
members](classlab_1_1_a_task_script-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.ATaskScript Class Reference<span class="mlabels"><span
class="mlabel">abstract</span></span>

</div>

</div>

</div>

<div class="contents">

Abstract class for task implementation.
[More...](classlab_1_1_a_task_script.html#details)

Inherits MonoBehaviour.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

abstract bool 
[Execute](classlab_1_1_a_task_script.html#a209085ebebfdc5524b332766b483cf82){.el}
()
 
The method that will be invoked by binded
[TaskNode](classlab_1_1_task_node.html "Node responsible for running binded task script. "){.el}
with current
[ATaskScript](classlab_1_1_a_task_script.html "Abstract class for task implementation. "){.el}.
[More...](#a209085ebebfdc5524b332766b483cf82)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Abstract class for task implementation.

Logic nodes need to be binded with implementations. Scripts that
inherits
[ATaskScript](classlab_1_1_a_task_script.html "Abstract class for task implementation. "){.el}
should be attached to your game object and added to
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}'s
slot. TaskNodes' index reference to the AiControllers' slot index.

Example below shows simple follow task implementation should look like.

<div class="fragment">

<div class="line">

<span class="keyword">using</span>
[UnityEngine](namespace_unity_engine.html){.code};

</div>

<div class="line">

<span class="keyword">using</span> [lab](namespacelab.html){.code};

</div>

<div class="line">

</div>

<div class="line">

<span class="keyword">public</span> <span class="keyword">class
</span>FollowTask : ATaskScript {

</div>

<div class="line">

@verbatim

</div>

<div class="line">

<span class="keyword">public</span> Transform follow;

</div>

<div class="line">

</div>

<div class="line">

<span class="keyword">public</span> <span
class="keyword">override</span> <span class="keywordtype">bool</span>
[Execute](classlab_1_1_a_task_script.html#a209085ebebfdc5524b332766b483cf82){.code}()
{

</div>

<div class="line">

transform.position = Vector3.Lerp(transform.position, follow.position,
Time.smoothDeltaTime);

</div>

<div class="line">

<span class="keywordflow">return</span> <span
class="keyword">true</span>;

</div>

<div class="line">

}

</div>

<div class="line">

<span class="keyword">@end</span>verbatim

</div>

<div class="line">

}

</div>

</div>

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#a209085ebebfdc5524b332766b483cf82 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ----- --- -- --- --                  | class="mlabel">pure                  |
|   abstract bool lab.ATaskScript.Exec | virtual</span></span>                |
| ute   (      )                       |                                      |
|   ---------------------------------- |                                      |
| ----- --- -- --- --                  |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

The method that will be invoked by binded
[TaskNode](classlab_1_1_task_node.html "Node responsible for running binded task script. "){.el}
with current
[ATaskScript](classlab_1_1_a_task_script.html "Abstract class for task implementation. "){.el}.

Returns
:   The result of execution. If true,
    [TaskNode](classlab_1_1_task_node.html "Node responsible for running binded task script. "){.el}
    binded with current
    [ATaskScript](classlab_1_1_a_task_script.html "Abstract class for task implementation. "){.el}
    will return true, otherwise node will return false.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/ATaskScript.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [ATaskScript](classlab_1_1_a_task_script.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
