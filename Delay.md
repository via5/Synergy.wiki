Delays are used for [[steps|Step]], [[unsynced modifiers|Modifier#unsynced-modifiers]] and for the [[natural morph progression|Morph modifier#natural-progression]]. They are used to add a delay at the end of a duration or in the middle of it.

### Step delays
<a href="https://user-images.githubusercontent.com/65577279/104872942-4024a880-591d-11eb-9a27-b6b989da8449.png"><img src="https://user-images.githubusercontent.com/65577279/104872942-4024a880-591d-11eb-9a27-b6b989da8449.png" height="400"></a>

A delay can be added in the middle or at the end of a step. This creates a period during which nothing happens. Once the delay finishes, execution resumes.

If the step is a half-move, the halfway delay becomes disabled. _Forwards end_ and _Backwards end_ are used instead. A half-move step executes for half its duration and pauses there before moving on to the next step. Once all steps have finished, half-move steps are then driven back down to 0 in reverse order. The _forwards end_ delay is executed when the step is at half, before moving to the next step, and _backwards end_ is executed once the step is back down to 0.

If _Same delay for all_ is unchecked, the delay duration can be set independently for _Halfway_, _Forwards end_ and _Backwards end_.

### Unsynced modifiers
<a href="https://user-images.githubusercontent.com/65577279/104872772-c2f93380-591c-11eb-9e05-50bf78783ca1.png"><img src="https://user-images.githubusercontent.com/65577279/104872772-c2f93380-591c-11eb-9e05-50bf78783ca1.png" height="400"></a>

A delay for an unsynced modifier can be set for when the duration is at half and when it reaches the end. Note that end delays can be cut short when the parent step notices that all other modifiers have finished. This is to avoid periods during which nothing happens. Halfway delays are always executed fully.

### Natural morph progression
The delay settings are the same as for unsynced modifiers.