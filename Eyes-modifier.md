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

### Targets
The _Add target_ button adds a new target. In the image below, three targets have been added.

<a href="https://user-images.githubusercontent.com/65577279/104874682-7ebc6200-5921-11eb-9fb7-70fa17bccdfb.png"><img src="https://user-images.githubusercontent.com/65577279/104874682-7ebc6200-5921-11eb-9fb7-70fa17bccdfb.png" height="400"></a>

There are three different types of eye targets: Rigidbody, Constant and Random.

#### Rigidbody target
<a href="https://user-images.githubusercontent.com/65577279/104874845-e1156280-5921-11eb-928a-1f6f222f4df9.png"><img src="https://user-images.githubusercontent.com/65577279/104874845-e1156280-5921-11eb-928a-1f6f222f4df9.png" height="400"></a>

A rigidbody target will move the eye target to the position of the selected rigidbody, following it if it moves. An offset can be added.

#### Constant target
<a href="https://user-images.githubusercontent.com/65577279/104874998-38b3ce00-5922-11eb-9dd3-d61d98a92616.png"><img src="https://user-images.githubusercontent.com/65577279/104874998-38b3ce00-5922-11eb-9dd3-d61d98a92616.png" height="400"></a>

TODO

#### Random target
<a href="https://user-images.githubusercontent.com/65577279/104876001-b4af1580-5924-11eb-903b-c9e44328998e.png"><img src="https://user-images.githubusercontent.com/65577279/104876001-b4af1580-5924-11eb-903b-c9e44328998e.png" height="400"></a>

A random target defines an rectangular area within which the eye target position can move. An inner area can also be defined that will be avoided. The area's coordinates ("reference" below) can be relative to any atom.

- _Distance_: Distance between the reference and the area, in the direction the reference is facing.
- _Offset_: Offset of the area relative to the reference.
- _Range_ : Size of the area.
- _Avoid range_: Size of an inner rectangle that will never be selected as a target.

#### Previews
<a href="https://user-images.githubusercontent.com/65577279/104876201-30a95d80-5925-11eb-896a-31405b0db0eb.png"><img src="https://user-images.githubusercontent.com/65577279/104876201-30a95d80-5925-11eb-896a-31405b0db0eb.png" height="400"></a>

It can be difficult to visualise exactly where the targets are in relation to a Person atom. Checking _Show previews_ will show visual aids for each target in the modifier.

<a href="https://user-images.githubusercontent.com/65577279/104876453-b927fe00-5925-11eb-8278-657e78adcb1f.png"><img src="https://user-images.githubusercontent.com/65577279/104876453-b927fe00-5925-11eb-8278-657e78adcb1f.png" height="400"></a>

The large sphere is where the current target wants to position the eyes. The smaller sphere is where the eye target _actually_ is, taking the minimum distance into account. If the target is farther than the minimum distance, the large and small spheres will be in the same position.

<a href="https://user-images.githubusercontent.com/65577279/104876729-43706200-5926-11eb-8ccd-6e311f79b5ad.png"><img src="https://user-images.githubusercontent.com/65577279/104876729-43706200-5926-11eb-8ccd-6e311f79b5ad.png" height="400"></a>

For random targets, the blue rectangle represents the range and the red rectangle is the avoid area. The blue sphere is the current random target. Every time the modifier looks for a new target, it will pick one at random within the blue area.
