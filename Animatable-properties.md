## Animatable properties
Because a Synergy instance can potentially have hundreds of parameters, they are not exported by default. To make a parameter available to other scripts, it must be marked as _animatable_, much like a morph. Selecting the _Pick animatable_ checkbox in the [[options|Options and presets]] will add a checkbox named _Animatable_ next to all the parameters that support it.

<a href="https://user-images.githubusercontent.com/65577279/104869008-def7d780-5912-11eb-9c68-4fd3b658828a.png"><img src="https://user-images.githubusercontent.com/65577279/104869008-def7d780-5912-11eb-9c68-4fd3b658828a.png" height="400"></a>

Once a parameter has been marked as animatable, it will be registered globally, allowing other plugins to change it. The _Manage animatable_ button in the options will show a new screen with all the animatable parameters.

<a href="https://user-images.githubusercontent.com/65577279/104869055-ffc02d00-5912-11eb-8c4e-1f18012b5876.png"><img src="https://user-images.githubusercontent.com/65577279/104869055-ffc02d00-5912-11eb-8c4e-1f18012b5876.png" height="400"></a>

Parameter names can be customised. Clicking _Remove_ is equivalent to unchecking the _Animtable_ checkbox on the parameter. The button will change into _Add_ when clicked, which will re-add the parameter. Removed parameters will disappear once the list is closed.


Note that once a parameter is used by another plugin, its name cannot be changed without breaking the link between that plugin and Synergy. Therefore, it is recommended to rename parameters manually immediately after making them animatable, before using them in other plugins. Although Synergy will give default names to parameters, they're not always very useful.

As an example, this is the [Timeline plugin by AcidBubbles](https://github.com/acidbubbles/vam-timeline) recognising Synergy parameters:

<a href="https://user-images.githubusercontent.com/65577279/104869119-3138f880-5913-11eb-9b99-d0dc2bbffc4e.png"><img src="https://user-images.githubusercontent.com/65577279/104869119-3138f880-5913-11eb-9b99-d0dc2bbffc4e.png" height="400"></a>

### On/off (bool) parameters
Some plugins can only manage numeric parameters ("floats"). Since Synergy also has on/off or enabled/disabled parameters ("bools"), those are exported twice, as a bool _and_ a float. For a parameter name `example`, there will be a bool parameter `example` and a float parameter `example.f`. They both control the same value. The float parameter will be equivalent to `false` when below 0.5 and `true` from 0.5 to 1.0.