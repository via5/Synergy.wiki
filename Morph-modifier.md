### Morph modifier
A morph modifier drives one or more morphs.

<a href="https://user-images.githubusercontent.com/65577279/104868205-bcfd5580-5910-11eb-88bb-07fb530e575b.png"><img src="https://user-images.githubusercontent.com/65577279/104868205-bcfd5580-5910-11eb-88bb-07fb530e575b.png" height="400"></a>

- _Morph progression_: Defines how multiple morphs are handled:
  - _Natural_: Drives all morphs randomly based on a master duration and delay.
  - _Concurrent_: Drives all morphs at the same time based on the modifier duration.
  - _Sequential_: Drives morphs one at a time in order based on the modifier duration. Each morph is driven once per duration.
  - _Random_: Drives morphs one at a time randomly. Morphs are shuffled before every round. If there is more than one morph, it is guaranteed that the same morph will not be executed twice in a row. Each morph is driven once per duration.

#### Natural progression
<a href="https://user-images.githubusercontent.com/65577279/104871833-22a20f80-591a-11eb-9a04-5a51b05b9f27.png"><img src="https://user-images.githubusercontent.com/65577279/104871833-22a20f80-591a-11eb-9a04-5a51b05b9f27.png" height="400"></a>

The natural progression has a master duration and delay. Each morph will be given its own copy of the master duration and delay so that they will be driven concurrently. Note the _Natural duration_ and _Natural delay_ buttons, independent of the modifier's own duration. With a natural progression, the modifier duration is mostly irrelevant, although it can act as a minimum time for which this modifier has to run.

#### Ordered progressions (sequential and random)
Ordered progressions have an additional setting _Hold halfway_. When unchecked, each morph will be driven from 0% to 100%, then back to 0% before moving to the next morph. When checked, a morph will be driven to 100% and held at this position while the subsequent morphs are handled. Once all morphs have been handled, they will be driven back to 0% in reverse order.

The modifier will move to the next morph every time its duration finishes.

#### Adding morphs
The _Morphs_ button at the bottom expands to a morph selection section.

<a href="https://user-images.githubusercontent.com/65577279/104868248-dbfbe780-5910-11eb-8f4f-abfe1d1f1c04.png"><img src="https://user-images.githubusercontent.com/65577279/104868248-dbfbe780-5910-11eb-8f4f-abfe1d1f1c04.png" height="400"></a>

Morphs are shown in a series of collapsible sections. Expanding sections will show the individual morphs with checkboxes. Checking a box will add the morph to the modifier.

The tall box at the top is a search box. When searching, the list of morphs becomes flat, showing only morphs without collapsible categories. The search is not case sensitive and the `*` character can be used as a wildcard. For example, `lip * in` will list `Lip Bottom In`, `Lip Bottom In Left` and `Lip bottom In Right`.

The _Show_ list can filter the list to show only morphs that are poses or only morphs that are not poses.

#### Selected morphs
Once morphs have been selected, they will appear under the collapsible button _Selected morphs_. Each morph can be configured individually.

<a href="https://user-images.githubusercontent.com/65577279/104868412-43199c00-5911-11eb-8055-c03cc5102562.png"><img src="https://user-images.githubusercontent.com/65577279/104868412-43199c00-5911-11eb-8055-c03cc5102562.png" height="400"></a>

- _Enabled_: Whether this morph is used.
- _Remove_: Removes the morph from the modifier.
- _Easing_: Determines how the actual value of the morph changes along with the duration. See [[Easings]].
- _Minimum_ and _Maximum_: These are [[movements|Movement]] and control the value that is applied to the morph throughout the duration of the modifier. When the duration starts, _minimum_ is used. As the duration elapses, the value of the morph moves towards _maximum_.
