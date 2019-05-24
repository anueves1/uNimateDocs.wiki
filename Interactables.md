The Interactable components are a set of components that allow you to recreate different interactions that the player might have with his environment without the need to use any animations.

These interactions include, but are not limited to: Opening doors, pushing buttons and moving levers.
You can try the demo out in the Scenes folder by opening the "First Person Demo" scene.

## Components

* **Opener :** This component is used on the root of the objects that are going to have some sort of interactable behavior, it cannot do much by itself. It's most important function is allowing you to set some settings for the interactable, and allowing the OpenerSystem to find the GameObjects that are interactable. 
* **Pivot :** This component marks the pivots that will allow your different interactable object's parts to move, rotate and scale according to the settings you use. The pivots always need to have an Opener script at the root of the object's hierarchy. 

