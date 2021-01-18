The storable modifier is used to interact with other plugins or to change arbitrary values in VaM. Various plugins and VaM will export parameters that can be driven by Synergy. For example, Synergy can play animations created in [AcidBubble's Timeline](https://github.com/acidbubbles/vam-timeline) or it could change various physics parameters on a rigidbody.

<a href="https://user-images.githubusercontent.com/65577279/104877284-8848c880-5927-11eb-9917-3903f33449c4.png"><img src="https://user-images.githubusercontent.com/65577279/104877284-8848c880-5927-11eb-9917-3903f33449c4.png" height="400"></a>

- _Atom_: The atom that contains the storable.
- _Storable_: The storable that contains the parameter.
- _Parameter_: The parameter to drive.

There is also a _Show only_ list, which is used to filter the storable and parameter lists. It can be set to show only floats, actions, bools, colors, URLs and strings, as well as only include parameters from plugins, or from anywhere. Once a parameter has been selected, the value of this setting is irrelevant.

Once a parameter has been selected, the controls under it can be used to set how the parameter changes over time.

### Floats
These are the simplest parameters. There are [[movement|Movement]] sliders that are used to drive the value of the parameter depending on the modifier duration.

### Actions
<a href="https://user-images.githubusercontent.com/65577279/104877661-4ec48d00-5928-11eb-9287-9e7e8ee0d763.png"><img src="https://user-images.githubusercontent.com/65577279/104877661-4ec48d00-5928-11eb-9287-9e7e8ee0d763.png" height="400"></a>

An internal value will be driven between _Minimum_ and _Maximum_ over the modifier duration. Once this value reaches the _Trigger at_ value, the action will be triggered. There are three values for _Trigger type_:

- _Reaching_: The action is triggered when the value is going up.
- _Leaving_: The action is triggered when the value is going down.
- _Both_: The action is triggered when the value is going up or down.

To trigger the action as soon as the modifier starts, all the values can be left to default (_Trigger at_ and movements are all 0 and _Trigger type_ is _Reaching_).

### Bools
Booleans (true/false values) are a bit funky. An internal value will be driven between _Minimum_ and _Maximum_ over the modifier duration. If this value is less than or equal to 0.5, the parameter will be set to `false`. If this value is greater than 0.5, the 

### Colors
Colors 1 and 2 must be selected. After that, the parameter value will be interpolated between the two colors, so that Color 1 is used when at 0.0 and Color 2 is used when at 1.0.

### Strings, string choosers and URLs
<a href="https://user-images.githubusercontent.com/65577279/104880076-f774eb80-592c-11eb-88fe-b48fcd334d2e.png"><img src="https://user-images.githubusercontent.com/65577279/104880076-f774eb80-592c-11eb-88fe-b48fcd334d2e.png" height="400"></a>

A list of strings can be created by clicking _Add new_, changing the text and clicking _Save changes_. Strings can be deleted with _Delete selected_. For string chooser parameters, there's an additional _Available strings_ above that shows the strings supported by the parameter. It is purely informational.

If there are _N_ strings in the list, the modifier duration will be divided into _N_ sections. Each section will set the parameter to its corresponding string.