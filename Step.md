## Step

<a href="https://user-images.githubusercontent.com/65577279/104870438-81fe2080-5916-11eb-8031-966a6e77087d.png"><img src="https://user-images.githubusercontent.com/65577279/104870438-81fe2080-5916-11eb-8031-966a6e77087d.png" height="400"></a>

### Progression
Steps are normally executed sequentially, but the progression type can be changed from the _Step progression_ list.

 - _Sequential_: Steps are executed one after the other.
 - _Random_: Steps are shuffled before every round. If there is more than one step, it is guaranteed that the same step will not be executed twice in a row.
 - _Concurrent_: Steps are all executed at the same time. This is equivalent to having one step with all the modifiers, but can be useful to better organise the modifiers.

### Step controls
- _Step enabled_: When unchecked, the step will never run.
- _Disable other steps_: Enables this step and disables all the other steps.
- _Enable all steps_: Enables all steps. Really.
- _Step paused_: Pauses the step where it currently is in its duration and disables it. Useful when testing half moves.

### Half move
A step is typically considered finished when its duration has elapsed completely, after which the next step is executed. When _Half move_ is enabled, a step will only execute up to half its duration before going to the next step. Once all steps have finished executing, Synergy will complete any half-move step in reverse order before doing the next round.

This can be useful for rudimentary animations. For example, step 1 could move an arm up and down and step 2 a hand left and right. If step 1 has _Half move_ enabled, then:
 - Step 1 moves the arm up and stops.
 - Step 2 moves the hand.
 - Step 1 moves the arm down.

Note that half moves don't interact well with some advanced features that change modifier synchronisation.


### Step duration
This controls how long the step executes for, as well as the timing for all modifiers. Modifiers are synchronised with their parent step by default. Modifiers will be driven from 0% to 100% during the first half of the duration, and from 100% to 0% for the second half. See [[Duration]] for more details.

<a href="https://user-images.githubusercontent.com/65577279/104866065-a43e7100-590b-11eb-95a1-801bd86d259e.png"><img src="https://user-images.githubusercontent.com/65577279/104866065-a43e7100-590b-11eb-95a1-801bd86d259e.png" height="400"></a>

### Repeat
A [random range duration](Duration#random-range). A simple way of repeating the step duration multiple times before moving on to the next step. The values are in seconds. The step duration will be repeated until the repeat duration is exceeded.

Note that this doesn't interact well with some features like ramping or modifiers that are not synchronised with the step. A more robust way of repeating movements is to create a step with a longer duration and use unsynchronised modifiers instead.

<a href="https://user-images.githubusercontent.com/65577279/104866296-33e41f80-590c-11eb-83e1-d55793cae902.png"><img src="https://user-images.githubusercontent.com/65577279/104866296-33e41f80-590c-11eb-83e1-d55793cae902.png" height="400"></a>

### Delay
Adds a [delay](Delay) in the middle and/or at the end of a step. This is a [duration](Duration), but changing its type to something else than _Random Range_ doesn't really make sense.

<a href="https://user-images.githubusercontent.com/65577279/104866335-524a1b00-590c-11eb-8531-8538c71cb96e.png"><img src="https://user-images.githubusercontent.com/65577279/104866335-524a1b00-590c-11eb-8531-8538c71cb96e.png" height="400"></a>
