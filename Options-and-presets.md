## Options and presets
Expanding the _Options and presets_ section in the top-right allows for changing options and save or load presets.

<a href="https://user-images.githubusercontent.com/65577279/104868807-70b31500-5912-11eb-87cf-5b27a1382331.png"><img src="https://user-images.githubusercontent.com/65577279/104868807-70b31500-5912-11eb-87cf-5b27a1382331.png" height="400"></a>

### Freezing options
The first two options specify how the _Freeze Motion/Sound_ checkbox interacts with Synergy:

- _Reset positions on freeze_: Whether all modifiers are temporarily reset to their default values when freezing. This will snap back the model to its default position when freezing and snap back to the last position when unfreezing.
- _Reset counters on thaw_: Whether all modifiers are reset to their default values when unfreezing.

### Animatable options
The next two buttons are for configuring animatable properties so other plugins can interact when them. See [[Animatable properties]]:

- _Pick animatable_: Adds a checkbox to all the properties that can be animated.
- _Manage animatables_: Shows all the properties that are currently marked as animatable and allow for renaming and deleting them.

### Global overlap
The next step in the sequence will start executing shortly before the current step finishes. This is called an _overlap_. The global overlap time sets the period during which the two steps will overlap. If set to 0, overlapping is disabled.

### Logging
Mostly for debugging, sets the log level and enables additional logging for debugging overlaps.

### Presets
The remaining buttons are for managing presets. Presets are saved in `Saves/Synergy` by default.

- _Save: use placeholders for atoms_: When saving a preset, the names of atoms are also written to the file. When loading a preset, if the atom name doesn't exist in the current scene, it is considered an error and the preset won't load. When this option is checked, the preset is saved with a special `$ATOM` placeholder instead, which is replaced by the containing atom on load. Useful when saving a generic preset that can be reused in a variety of scenes.

Full presets (`.syn` files):
- _Full: save_: Saves a preset contains all the steps and their modifiers.
- _Full: load, replace everything_: Loads a full preset and replaces everything in the current instance.
- _Full: load, append steps_: Loads a full preset and appends all of its steps to the current instance.

Step presets (`.synstep` files):
- _Step: save current_: Saves the current step.
- _Step: load, replace current_: Replaces the current step by the preset.
- _Step: load, add modifiers to current step_: Extracts all the modifiers from the step preset and appends them to the current step.
- _Step: load, append as new step_: Loads the step preset as a new step.

Modifier presets (`.synmodifier` files):
- _Modifier: save current_: Saves the current modifier.
- _Modifier: load, replace current_: Replaces the current modifier by the preset.
- _Modifier: load, append to current step_: Loads the modifier preset as a new modifier in the current step.