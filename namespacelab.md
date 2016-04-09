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

-   [<span>Packages</span>](namespaces.html)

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

[Classes](#nested-classes)

</div>

<div class="headertitle">

<div class="title">

lab Namespace Reference

</div>

</div>

</div>

<div class="contents">

[]() Classes {#classes .groupheader}
------------

class  
[AFlowNode](classlab_1_1_a_flow_node.html){.el}
 
Abstract, base class for flow nodes.
[More...](classlab_1_1_a_flow_node.html#details)\
 
class  
[AiBehaviour](classlab_1_1_ai_behaviour.html){.el}
 
Data asset with parameters and behaviour trees.
[More...](classlab_1_1_ai_behaviour.html#details)\
 
class  
[AiBlackboard](classlab_1_1_ai_blackboard.html){.el}
 
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}
with global information for current behaviour.
[More...](classlab_1_1_ai_blackboard.html#details)\
 
class  
[AiController](classlab_1_1_ai_controller.html){.el}
 
Component to control ai behaviour.
[More...](classlab_1_1_ai_controller.html#details)\
 
class  
[AiTree](classlab_1_1_ai_tree.html){.el}
 
Behaviour tree with ai logic.
[More...](classlab_1_1_ai_tree.html#details)\
 
class  
[ANode](classlab_1_1_a_node.html){.el}
 
Base abstract class for
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}
nodes. [More...](classlab_1_1_a_node.html#details)\
 
class  
[AParameterNode](classlab_1_1_a_parameter_node.html){.el}
 
Abstract, generic, base class for parameter nodes.
[More...](classlab_1_1_a_parameter_node.html#details)\
 
class  
[ASerializableParameter](classlab_1_1_a_serializable_parameter.html){.el}
 
Generic abstract class for dictionary serialization.
[More...](classlab_1_1_a_serializable_parameter.html#details)\
 
class  
[ATaskScript](classlab_1_1_a_task_script.html){.el}
 
Abstract class for task implementation.
[More...](classlab_1_1_a_task_script.html#details)\
 
class  
[BoolParameter](classlab_1_1_bool_parameter.html){.el}
 
Serializable bool parameter.
[More...](classlab_1_1_bool_parameter.html#details)\
 
class  
[BoolParameterNode](classlab_1_1_bool_parameter_node.html){.el}
 
Parameter node that provides possibility for comparing
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}'s
bool values. [More...](classlab_1_1_bool_parameter_node.html#details)\
 
class  
[FloatParameter](classlab_1_1_float_parameter.html){.el}
 
Serializable float parameter.
[More...](classlab_1_1_float_parameter.html#details)\
 
class  
[FloatParameterNode](classlab_1_1_float_parameter_node.html){.el}
 
Parameter node that provides possibility for comparing
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}'s
float values. [More...](classlab_1_1_float_parameter_node.html#details)\
 
class  
[IntParameter](classlab_1_1_int_parameter.html){.el}
 
Serializable int parameter.
[More...](classlab_1_1_int_parameter.html#details)\
 
class  
[IntParameterNode](classlab_1_1_int_parameter_node.html){.el}
 
Parameter node that provides possibility for comparing
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}'s
int values. [More...](classlab_1_1_int_parameter_node.html#details)\
 
class  
[InverterNode](classlab_1_1_inverter_node.html){.el}
 
Flow node that inverts result from run.
[More...](classlab_1_1_inverter_node.html#details)\
 
class  
[RepeaterNode](classlab_1_1_repeater_node.html){.el}
 
Flow node that always repeats running child node.
[More...](classlab_1_1_repeater_node.html#details)\
 
class  
[SelectorNode](classlab_1_1_selector_node.html){.el}
 
One of the most important flow nodes. If one of child nodes returns true
after run,
[SelectorNode](classlab_1_1_selector_node.html "One of the most important flow nodes. If one of child nodes returns true after run, SelectorNode also will return true. "){.el}
also will return true.
[More...](classlab_1_1_selector_node.html#details)\
 
class  
[SequenceNode](classlab_1_1_sequence_node.html){.el}
 
One of the most important flow nodes. If one of child nodes returns
false after run,
[SequenceNode](classlab_1_1_sequence_node.html "One of the most important flow nodes. If one of child nodes returns false after run, SequenceNode also will return false. "){.el}
also will return false.
[More...](classlab_1_1_sequence_node.html#details)\
 
class  
[StringParameter](classlab_1_1_string_parameter.html){.el}
 
Serializable string parameter.
[More...](classlab_1_1_string_parameter.html#details)\
 
class  
[StringParameterNode](classlab_1_1_string_parameter_node.html){.el}
 
Parameter node that provides possibility for comparing
[AiBlackboard](classlab_1_1_ai_blackboard.html "AiBlackboard with global information for current behaviour. "){.el}'s
string values.
[More...](classlab_1_1_string_parameter_node.html#details)\
 
class  
[SucceederNode](classlab_1_1_succeeder_node.html){.el}
 
Flow node that always returns success from run.
[More...](classlab_1_1_succeeder_node.html#details)\
 
class  
[TaskNode](classlab_1_1_task_node.html){.el}
 
Node responsible for running binded task script.
[More...](classlab_1_1_task_node.html#details)\
 
class  
[TreeNode](classlab_1_1_tree_node.html){.el}
 
Node that gives possibility to run other
[AiTree](classlab_1_1_ai_tree.html "Behaviour tree with ai logic. "){.el}.
[More...](classlab_1_1_tree_node.html#details)\
 

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
