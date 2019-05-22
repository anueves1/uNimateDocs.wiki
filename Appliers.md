## What are they?

The appliers are components that allow you to add forces to the different springs without having to write any kind of code. These components are usually better when used for smaller things, in order to create background effects or the sort.

There are currently 2 applier components:

* **Force Applier :** Allows you to apply a force to an object. This force can either be a wave force or just a simple constant force. The good thing about this applier is that it saves you the time of having to write the code manually in order to apply simple forces. This specific applier is also used in the Character Hits demo, where it applies the forces to the different character bones!

** Note : ** The force applier can also be made to only apply its force at specific times, this can be done via a script, or the below-mentioned **Collision Force Applier**. Also, in order to do this, the applier must be set to apply via "Code" or "Once".

* **Input Applier :** Allows you to apply a force that takes into account the player's input to an object. This type of applier is more useful for creating simple moving things that you might want the player to control. 

## Applier Utilities

* **Collision Force Applier :** This component detects if a collision has happened to the object that it is attached to, and if so, it makes a ** Force Applier ** component apply it's values.