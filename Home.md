## Getting started
You can add the plugin on a Person or on any atom. Synergy doesn't really care where it's added. Adding it to a Person will automatically use that Person by default anywhere Synergy needs an atom, that's all. All atoms in a scene can be controlled from one plugin instance.

After the plugin has been added, the user interface is empty. _Insert step after_ or _before_ will add a new [[step|Step]]. When there are no steps, both are equivalent.

<a href="https://user-images.githubusercontent.com/65577279/104861607-8a4a6180-58fe-11eb-9217-e02664737657.png"><img src="https://user-images.githubusercontent.com/65577279/104861607-8a4a6180-58fe-11eb-9217-e02664737657.png" width="300"></a>

Once a step has been added, _Add modifier_ will add a new [[modifier|Modifier]] in this step.

<a href="https://user-images.githubusercontent.com/65577279/104861611-8b7b8e80-58fe-11eb-8923-4545bd7543e2.png"><img src="https://user-images.githubusercontent.com/65577279/104861611-8b7b8e80-58fe-11eb-8923-4545bd7543e2.png" width="300"></a>

Synergy now has one step and one modifier in this step. When there are more than one step, or more than one modifier in the selected step, the lists at the top can be used to switch between them.

<a href="https://user-images.githubusercontent.com/65577279/104861612-8cacbb80-58fe-11eb-8404-6fcfa28e6450.png"><img src="https://user-images.githubusercontent.com/65577279/104861612-8cacbb80-58fe-11eb-8404-6fcfa28e6450.png" width="300"></a>

The left side is used to configure the [[step|Step]]. The right side configures a [[modifier|Modifier]]. Other steps or modifiers can be added using the buttons below the lists.

Adding steps:

 - _Insert step before_: Adds a new step before the current one.
 - _Insert step after_: Adds a new step after the current one.
 - _Clone step_: Adds a new step after the current one with the same settings and modifiers as the current one.

Note that steps cannot currently be re-ordered.

Adding modifiers:

 - _Add modifier_: Adds a new modifier. Note that the order of modifiers doesn't matter and new modifiers are always added at the end. Modifiers are always executed concurrently.
 - _Clone modifier_: Adds a new modifier that is an exact copy of the current one.
 - _Clone modifier zero values_: Adds a new modifier that is a copy of the current one, except for any value that drives something, such as movements for rigidbodies. This is a useful shortcut when adding modifiers that are similar to the current one, without the character model moving unexpectedly because of compounding modifiers.
 - _Clone modifier zero synced_: Same thing as _Clone modifier zero values_, but the new modifier will be synced to the current one. This is equivalent to cloning the modifier, setting _Sync_ to _Other modifier_ and selecting the current modifier.


### User interface
Some widgets are used extensively in Synergy:

- Collapsible: a button with an arrow on it. Clicking the button will expand or collapse this section.

  <img src="https://user-images.githubusercontent.com/65577279/104861838-5f144200-58ff-11eb-9993-792a0ff89d39.png">
  <img src="https://user-images.githubusercontent.com/65577279/104861852-6c313100-58ff-11eb-8f0b-0ab02713a00c.png">

- Confirm button: a combination of a checkbox and a button. Used to confirm destructive operations, such as deleting steps. Check the checkbox first to make the button available to click.

  <img src="https://user-images.githubusercontent.com/65577279/104861868-781cf300-58ff-11eb-87fc-abb5638d68a3.png">

### Simple head animation
 1. Add `Synergy.cslist` to a Person atom.
 2. Insert a new step.
 3. In this step, add a new modifier.
 4. Scroll down and click the _Duration_ button on the left to expand it. This controls how long the step will run.
 5. Change _Duration_ from 1 second to 2 second.

Now to set up the modifier.

 6. On the right, set the _Type_ of the modifier to _Rigidbody_. A rigidbody modifier applies forces or torque to body parts.
 7. Note that the _Atom_ field automatically selects the atom that contains the plugin. If there are other Person atoms in the scene, another one may be selected here.
 8. Select _head_ as the _Receiver_. The receiver is the body part that is controlled by the modifier.
 9. Scroll down. Set _Minimum_ to -100 and _Maximum_ to 100. These are forces applied to the head.

The Person's head should now be moving left to right every two seconds.

<a href="https://user-images.githubusercontent.com/65577279/104863926-8110c300-5905-11eb-9cbd-8a72a19c2223.png"><img src="https://user-images.githubusercontent.com/65577279/104863926-8110c300-5905-11eb-9cbd-8a72a19c2223.png" height="500"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://user-images.githubusercontent.com/65577279/104864190-4d826880-5906-11eb-936e-ab8321785076.gif"><img src="https://user-images.githubusercontent.com/65577279/104864190-4d826880-5906-11eb-936e-ab8321785076.gif"></a>