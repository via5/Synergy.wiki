The Eyes modifier controls the eye movement of a Person atom. It has one or more targets that change the position of the Person's `eyeTargetControl`.

<a href="https://user-images.githubusercontent.com/65577279/104873566-d0afb880-591e-11eb-87a9-1930b19fa065.png"><img src="https://user-images.githubusercontent.com/65577279/104873566-d0afb880-591e-11eb-87a9-1930b19fa065.png" height="400"></a>

### Duration
For natural eye movements, it is recommended to make this an unsynced modifier and set an end delay only. Each time the duration finishes, the modifier will pick a new target at random. End delays are not taken into account by the step when determining if unsynced modifiers need more time to execute and so won't create an unnatural pause.

### Saccade
<a href="https://user-images.githubusercontent.com/65577279/104873883-867b0700-591f-11eb-9a2c-f1287bdafcb2.png"><img src="https://user-images.githubusercontent.com/65577279/104873883-867b0700-591f-11eb-9a2c-f1287bdafcb2.png" height="400"></a>

A _saccade_ is a rapid, random eye movement. It is a more realistic behaviour since the human eye does not typically stay fixated. In Synergy, a saccade is a small, random offset that is regularly applied to the current target.

- Saccade [[duration|Duration]]: Time after which a new offset is applied to the current target.
- _Saccade minimum_ and _maximum_: The range of the random offset.

### Focus time
<a href="https://user-images.githubusercontent.com/65577279/104874147-33558400-5920-11eb-88a9-841e510a4fce.png"><img src="https://user-images.githubusercontent.com/65577279/104874147-33558400-5920-11eb-88a9-841e510a4fce.png" height="400"></a>

The _focus time_ is the time during which the eye position is smoothly moved over to the next target. The position is interpolated between the current and next target over the focus time.

### Avoiding cross-eyed
The _Minimum distance (avoids cross-eyed)_ setting sets a minimum distance between the `head` of the Person and the current target. If the target's position is closer than the minimum distance, it is moved away from the head in the same direction as the target. This makes sure the target is never too close to the head, which makes the eyes look unnatural.

### MacGruber's gaze
Synergy integrates with MacGruber's Gaze plugin, a component of their wonderful [Life plugin](https://hub.virtamate.com/resources/life.165). When Synergy detects that the Gaze plugin is available on the selected Person atom, three choices are given:

<a href="https://user-images.githubusercontent.com/65577279/104874469-0a81be80-5921-11eb-934f-0e0fef11aa24.png"><img src="https://user-images.githubusercontent.com/65577279/104874469-0a81be80-5921-11eb-934f-0e0fef11aa24.png" height="400"></a>

- _Don't change_: The Gaze plugin is left as-is.
- _Enable_: While this modifier runs, the Gaze plugin is enabled.
- _Disable_: While this modifier runs, the Gaze plugin is disabled.

### Blinking
Similar to the Gaze settings, this determines whether automatic blinking is enabled. This changes the "Auto Blink" setting under "Auto Behaviours" for this Person atom.

- _Don't change_: The blink setting is left as-is.
- _Enable_: While this modifier runs, blinking is enabled.
- _Disable_: While this modifier runs, blinking is disabled.
