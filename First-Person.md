The first person components are a set of components that allow you to make a fps game that looks and feels good without using any kind of animations, everything is done procedurally!

You can try the demo out in the Scenes folder by opening the "First Person Demo" scene.

## Components

* **Bob :** Makes the camera/weapon bob up and down when the player character moves.
* **Breath :** Simulates the breathing (Idle) effect that guns usually have in first person shooters.
* **Fall :** Makes the camera/weapon react to the player's falling by tilting back.
* **Sway :** Makes the object it is attached on react to the mouse input of the player and rotate its object based on that.
* **Roll :** It works just like the bob component, the only difference is that it acts on the rotation of the object, and not on the position.
* **Strafe :** Tilts the camera/weapon when the player moves.
* **Offset :** Moves and rotates the camera/weapon in the correct position/rotation that the current player's state requires.
* **Lean :** Moves and rotates the camera/weapon when leaning input is applied to simulate a person leaning. (Q/E)
* **Movement Data :** Contains different values that can be changed to make the other component look different based on the player's state. It also has the player's current state.
* **Shoot :** Recreates the effect of shooting a weapon.
* **Shoot Continuous :** Allows the weapon/camera to keep adding forces until a specific point is reached, this simulates the recoil.