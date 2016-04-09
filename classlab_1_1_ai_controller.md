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
[List of all members](classlab_1_1_ai_controller-members.html)

</div>

<div class="headertitle">

<div class="title">

lab.AiController Class Reference

</div>

</div>

</div>

<div class="contents">

Component to control ai behaviour.
[More...](classlab_1_1_ai_controller.html#details)

Inherits MonoBehaviour.

[]() Public Member Functions {#public-member-functions .groupheader}
----------------------------

void 
[SetInt](classlab_1_1_ai_controller.html#a91432bef424a1aa84ca572ac568deb91){.el}
(string key, int val)
 
Sets int parameters for ai behaviour.
[More...](#a91432bef424a1aa84ca572ac568deb91)\
 
int 
[GetInt](classlab_1_1_ai_controller.html#a38a0a0b6411c4003e42430d3e61a89a3){.el}
(string key)
 
Gets int parameters for ai behaviour.
[More...](#a38a0a0b6411c4003e42430d3e61a89a3)\
 
void 
[SetFloat](classlab_1_1_ai_controller.html#a0453125a5a2f08773182dac653e0c16e){.el}
(string key, float val)
 
Sets float parameters for ai behaviour.
[More...](#a0453125a5a2f08773182dac653e0c16e)\
 
float 
[GetFloat](classlab_1_1_ai_controller.html#ac33fd1d7e4c6f104c92c6c6148bb9020){.el}
(string key)
 
Gets float parameters for ai behaviour.
[More...](#ac33fd1d7e4c6f104c92c6c6148bb9020)\
 
void 
[SetBool](classlab_1_1_ai_controller.html#ab522d352e3ebb1e55d758f2ccc758e82){.el}
(string key, bool val)
 
Sets bool parameters for ai behaviour.
[More...](#ab522d352e3ebb1e55d758f2ccc758e82)\
 
bool 
[GetBool](classlab_1_1_ai_controller.html#ac5222fa94965beaadf2b3ff01c197ef5){.el}
(string key)
 
Gets bool parameters for ai behaviour.
[More...](#ac5222fa94965beaadf2b3ff01c197ef5)\
 
void 
[SetString](classlab_1_1_ai_controller.html#a2f95cb78e7e6139e1dc626bb6b2c04b7){.el}
(string key, string val)
 
Sets string parameters for ai behaviour.
[More...](#a2f95cb78e7e6139e1dc626bb6b2c04b7)\
 
string 
[GetString](classlab_1_1_ai_controller.html#a8591a5e71e567f574ad9da09505fc518){.el}
(string key)
 
Gets string parameters for ai behaviour.
[More...](#a8591a5e71e567f574ad9da09505fc518)\
 
bool 
[Run](classlab_1_1_ai_controller.html#aeeeff8e8f825c299d3edfa80d06ae9ee){.el}
(int i=0)
 
Runs tree behaviour. [More...](#aeeeff8e8f825c299d3edfa80d06ae9ee)\
 
[]() Properties {#properties .groupheader}
---------------

[AiBehaviour](classlab_1_1_ai_behaviour.html){.el} 
[Behaviour](classlab_1_1_ai_controller.html#aa84445dffd5a7830e09c8affcda671fc){.el}` [get, set]`
 
Gets/Sets Behaviour for current
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}.
[More...](#aa84445dffd5a7830e09c8affcda671fc)\
 
List&lt; [ATaskScript](classlab_1_1_a_task_script.html){.el} &gt; 
[Tasks](classlab_1_1_ai_controller.html#af21c458fd31c3ed5f1e2045c57078818){.el}` [get, set]`
 
Sets/Gets task list. [More...](#af21c458fd31c3ed5f1e2045c57078818)\
 
IntParameter.KeyCollection 
[IntKeys](classlab_1_1_ai_controller.html#ab0b94694b53ada2657110111a0bd7d46){.el}` [get]`
 
Gets all int parameters keys.
[More...](#ab0b94694b53ada2657110111a0bd7d46)\
 
FloatParameter.KeyCollection 
[FloatKeys](classlab_1_1_ai_controller.html#adfe12df2fb2f136f6e1916b0cd7ea49d){.el}` [get]`
 
Gets all float parameters keys.
[More...](#adfe12df2fb2f136f6e1916b0cd7ea49d)\
 
BoolParameter.KeyCollection 
[BoolKeys](classlab_1_1_ai_controller.html#aba80d7d80d33b727a9420d89fb6c8c1b){.el}` [get]`
 
Gets all bool parameters keys.
[More...](#aba80d7d80d33b727a9420d89fb6c8c1b)\
 
StringParameter.KeyCollection 
[StringKyes](classlab_1_1_ai_controller.html#a832324801ebef6534e1f38bdeb5781b5){.el}` [get]`
 
Gets all string parameters keys.
[More...](#a832324801ebef6534e1f38bdeb5781b5)\
 
[](){#details}
Detailed Description {#detailed-description .groupheader}
--------------------

<div class="textblock">

Component to control ai behaviour.

[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}
inherits from MonoBehaviour, so this one should be attached to your game
object. It is also responsible for binding tasks scripts with the logic
(trees' tasks). Simply attach an
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}
asset and tasks scripts. Use
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}
to modificate
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el}'s
parameters. Each
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}
has its own copy of state for attached
[AiBehaviour](classlab_1_1_ai_behaviour.html "Data asset with parameters and behaviour trees. "){.el},
that means you can use same behaviour trees for many controllers.

This sample shows how to update parameters for current controller and
run default behaviour tree.

<div class="fragment">

<div class="line">

<span class="keyword">using</span>
[UnityEngine](namespace_unity_engine.html){.code};

</div>

<div class="line">

<span class="keyword">using</span>
[System](namespace_system.html){.code}.Collections;

</div>

<div class="line">

<span class="keyword">using</span> [lab](namespacelab.html){.code};

</div>

<div class="line">

</div>

<div class="line">

<span class="keyword">public</span> <span class="keyword">class
</span>ExampleClass : MonoBehaviour {

</div>

<div class="line">

<span class="keyword">public</span> AiController controller;

</div>

<div class="line">

<span class="keywordtype">void</span> Start() {

</div>

<div class="line">

controller.SetInt(<span class="stringliteral">"money"</span>, 10);

</div>

<div class="line">

<span class="keywordflow">if</span> (!controller.Run()) {

</div>

<div class="line">

Debug.Log(<span class="stringliteral">"first tree failed."</span>);

</div>

<div class="line">

}

</div>

<div class="line">

}

</div>

<div class="line">

}

</div>

</div>

</div>

Member Function Documentation {#member-function-documentation .groupheader}
-----------------------------

[](){#ac5222fa94965beaadf2b3ff01c197ef5 .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------------- --- --------- ------- --- --
  bool lab.AiController.GetBool   (   string    *key*   )   
  ------------------------------- --- --------- ------- --- --

</div>

<div class="memdoc">

Gets bool parameters for ai behaviour.

Parameters

:   ----- ----------------------------------
      key   The name of the bool parameters.
      ----- ----------------------------------

<!-- -->

Returns
:   The value for the bool parameters.

</div>

</div>

[](){#ac33fd1d7e4c6f104c92c6c6148bb9020 .anchor}
<div class="memitem">

<div class="memproto">

  --------------------------------- --- --------- ------- --- --
  float lab.AiController.GetFloat   (   string    *key*   )   
  --------------------------------- --- --------- ------- --- --

</div>

<div class="memdoc">

Gets float parameters for ai behaviour.

Parameters

:   ----- -----------------------------------
      key   The name of the float parameters.
      ----- -----------------------------------

<!-- -->

Returns
:   The value for the float parameters.

</div>

</div>

[](){#a38a0a0b6411c4003e42430d3e61a89a3 .anchor}
<div class="memitem">

<div class="memproto">

  ----------------------------- --- --------- ------- --- --
  int lab.AiController.GetInt   (   string    *key*   )   
  ----------------------------- --- --------- ------- --- --

</div>

<div class="memdoc">

Gets int parameters for ai behaviour.

Parameters

:   ----- ---------------------------------
      key   The name of the int parameters.
      ----- ---------------------------------

<!-- -->

Returns
:   The value for the int parameters.

</div>

</div>

[](){#a8591a5e71e567f574ad9da09505fc518 .anchor}
<div class="memitem">

<div class="memproto">

  ----------------------------------- --- --------- ------- --- --
  string lab.AiController.GetString   (   string    *key*   )   
  ----------------------------------- --- --------- ------- --- --

</div>

<div class="memdoc">

Gets string parameters for ai behaviour.

Parameters

:   ----- ------------------------------------
      key   The name of the string parameters.
      ----- ------------------------------------

<!-- -->

Returns
:   The value for the string parameters.

</div>

</div>

[](){#aeeeff8e8f825c299d3edfa80d06ae9ee .anchor}
<div class="memitem">

<div class="memproto">

  --------------------------- --- ------ ----------- --- --
  bool lab.AiController.Run   (   int    *i* = `0`   )   
  --------------------------- --- ------ ----------- --- --

</div>

<div class="memdoc">

Runs tree behaviour.

Parameters

:   --- -------------------------------------------
      i   Index of tree to run. Default value is 0.
      --- -------------------------------------------

<!-- -->

Returns
:   True if tree succeed. Otherwise false.

</div>

</div>

[](){#ab522d352e3ebb1e55d758f2ccc758e82 .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------------- --- --------- --------
  void lab.AiController.SetBool   (   string    *key*,
                                      bool      *val* 
                                  )             
  ------------------------------- --- --------- --------

</div>

<div class="memdoc">

Sets bool parameters for ai behaviour.

Parameters

:   ----- ----------------------------------------
      key   The name of the bool parameters.
      val   The new value for the bool parameters.
      ----- ----------------------------------------

</div>

</div>

[](){#a0453125a5a2f08773182dac653e0c16e .anchor}
<div class="memitem">

<div class="memproto">

  -------------------------------- --- --------- --------
  void lab.AiController.SetFloat   (   string    *key*,
                                       float     *val* 
                                   )             
  -------------------------------- --- --------- --------

</div>

<div class="memdoc">

Sets float parameters for ai behaviour.

Parameters

:   ----- -----------------------------------------
      key   The name of the float parameters.
      val   The new value for the float parameters.
      ----- -----------------------------------------

</div>

</div>

[](){#a91432bef424a1aa84ca572ac568deb91 .anchor}
<div class="memitem">

<div class="memproto">

  ------------------------------ --- --------- --------
  void lab.AiController.SetInt   (   string    *key*,
                                     int       *val* 
                                 )             
  ------------------------------ --- --------- --------

</div>

<div class="memdoc">

Sets int parameters for ai behaviour.

Parameters

:   ----- ---------------------------------------
      key   The name of the int parameters.
      val   The new value for the int parameters.
      ----- ---------------------------------------

</div>

</div>

[](){#a2f95cb78e7e6139e1dc626bb6b2c04b7 .anchor}
<div class="memitem">

<div class="memproto">

  --------------------------------- --- --------- --------
  void lab.AiController.SetString   (   string    *key*,
                                        string    *val* 
                                    )             
  --------------------------------- --- --------- --------

</div>

<div class="memdoc">

Sets string parameters for ai behaviour.

Parameters

:   ----- ------------------------------------------
      key   The name of the string parameters.
      val   The new value for the string parameters.
      ----- ------------------------------------------

</div>

</div>

Property Documentation {#property-documentation .groupheader}
----------------------

[](){#aa84445dffd5a7830e09c8affcda671fc .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ---------                            | class="mlabel">set</span></span>     |
|   [AiBehaviour](classlab_1_1_ai_beha |                                      |
| viour.html){.el} lab.AiController.Be |                                      |
| haviour                              |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ---------                            |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets/Sets Behaviour for current
[AiController](classlab_1_1_ai_controller.html "Component to control ai behaviour. "){.el}.

</div>

</div>

[](){#aba80d7d80d33b727a9420d89fb6c8c1b .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ---------------------                | class="mlabel">get</span></span>     |
|   BoolParameter.KeyCollection lab.Ai |                                      |
| Controller.BoolKeys                  |                                      |
|   ---------------------------------- |                                      |
| ---------------------                |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets all bool parameters keys.

</div>

</div>

[](){#adfe12df2fb2f136f6e1916b0cd7ea49d .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -----------------------              | class="mlabel">get</span></span>     |
|   FloatParameter.KeyCollection lab.A |                                      |
| iController.FloatKeys                |                                      |
|   ---------------------------------- |                                      |
| -----------------------              |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets all float parameters keys.

</div>

</div>

[](){#ab0b94694b53ada2657110111a0bd7d46 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -------------------                  | class="mlabel">get</span></span>     |
|   IntParameter.KeyCollection lab.AiC |                                      |
| ontroller.IntKeys                    |                                      |
|   ---------------------------------- |                                      |
| -------------------                  |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets all int parameters keys.

</div>

</div>

[](){#a832324801ebef6534e1f38bdeb5781b5 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| -------------------------            | class="mlabel">get</span></span>     |
|   StringParameter.KeyCollection lab. |                                      |
| AiController.StringKyes              |                                      |
|   ---------------------------------- |                                      |
| -------------------------            |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Gets all string parameters keys.

</div>

</div>

[](){#af21c458fd31c3ed5f1e2045c57078818 .anchor}
<div class="memitem">

<div class="memproto">

+--------------------------------------+--------------------------------------+
|   ---------------------------------- | <span class="mlabels"><span          |
| ------------------------------------ | class="mlabel">get</span><span       |
| ------------------                   | class="mlabel">set</span></span>     |
|   List&lt;[ATaskScript](classlab_1_1 |                                      |
| _a_task_script.html){.el}&gt; lab.Ai |                                      |
| Controller.Tasks                     |                                      |
|   ---------------------------------- |                                      |
| ------------------------------------ |                                      |
| ------------------                   |                                      |
+--------------------------------------+--------------------------------------+

</div>

<div class="memdoc">

Sets/Gets task list.

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:
-   lab/Assets/lab/Scripts/AiController.cs

</div>

</div>

<div id="nav-path" class="navpath">

-   [lab](namespacelab.html){.el}
-   [AiController](classlab_1_1_ai_controller.html){.el}
-   Generated by
    [![doxygen](doxygen.png){.footer}](http://www.doxygen.org/index.html)
    1.8.11

</div>
