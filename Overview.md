_USpring_ is a system created in order to assist with the creation of springs and springed objects, it provides a set of built-in robust components and systems, built from the ground up in [ECS](https://unity.com/dots) for your game. 

As the name of the system implies, it contains 3 main components that will help you :
* Translator
* Rotator
* Scaler

The job these components have is to process a velocity that is given to them, and apply spring physics to whatever object they're assign to. The way they do this is by using [Hooke's Law](https://en.wikipedia.org/wiki/Hooke%27s_law) on the corresponding property of the objects transform.

The properties each of these components changes are the reason why the component's names are the current ones. Just for the sake of clarifying, here is what each component changes : 
* Translator - Position
* Rotator - Rotation
* Scaler - Scale
