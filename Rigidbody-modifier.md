## Rigidbody modifier
A rigidbody modifier is used to drive rigidbodies, such as the head or hips.

<a href="https://user-images.githubusercontent.com/65577279/104867787-aacee780-590f-11eb-8350-7443fc02656c.png"><img src="https://user-images.githubusercontent.com/65577279/104867787-aacee780-590f-11eb-8350-7443fc02656c.png" height="400"></a>

- _Atom_: The atom that owns the rigidbody. Synergy doesn't care which atom contains the plugin, it can drive any atom in a scene. It only uses the containing atom as a default for new rigidbody modifiers (if the atom contains a rigidbody).

- _Receiver_: The rigidbody to drive.

- _Move type_: How to move the rigidbody:
   - _Relative force_: Adds a relative force to the rigidbody, making it move in a direction. The direction is relative to the rigidbody's coordinate system.
   - _Relative torque_: Adds a relative torque to the rigidbody, making it rotate in a direction. The direction is relative to the rigidbody's coordinate system.
   - _Force_: Adds an absolute force to the rigidbody, making it move in a direction that is independent of the orientation of the rigidbody.
   - _Torque_: Adds an absolute torque to the rigidbody, making it rotate in a direction that is independent of the orientation of the rigidbody.

- _Direction_: For forces, the direction in which the force is applied. For torques, the axis around which the rigidbody rotates.

- _Easing_: Determines how the actual magnitude of the force or torque changes along with the duration. See [[Easings]].

- _Minimum_ and _Maximum_: These are [[movements|Movement]] and control the force or torque that is applied throughout the duration of the modifier. When the duration starts, _minimum_ is used. As the duration elapses, the magnitude of the force or torque moves towards _maximum_.