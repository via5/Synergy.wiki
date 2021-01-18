## Movement
Movements are used throughout Synergy, such as in rigidbody and morph modifiers.

<a href="https://user-images.githubusercontent.com/65577279/104869474-1fa42080-5914-11eb-89f7-dcb5b84c77a2.png"><img src="https://user-images.githubusercontent.com/65577279/104869474-1fa42080-5914-11eb-89f7-dcb5b84c77a2.png" height="400"></a>

Movements have _minimum_ and _maximum_ values that are used to drive various objects based on a [[duration|Duration]]. As a duration elapses, the _magnitude_ of a movement moves towards the maximum and then back down to the minimum.

The _range_ is used to generate random values. For example, if the _minimum_ is 5 and the random range is 1, then the actual minimum will be randomised between 4 and 6 inclusively. If 0, the value is always exact.

_Change interval_ is the time in seconds before a new random value is generated. If 0, the value is randomised every time it is used.

_Randomize half_ divides the movement by two and sets the random range to the same value. For example, if the movement is 100, it becomes 50 and the random range is also set to 50.