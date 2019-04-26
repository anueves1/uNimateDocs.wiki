_USpring_ is a system created in order to assist with the creation of springs and springed objects, it provides a set of  robust components and systems, built from the ground up in [ECS](https://unity.com/dots) for your game. 

It contains 3 main components that will help you :
* [Translator](https://github.com/anueves1/USpringDocs/wiki/Translator)
* [Rotator](https://github.com/anueves1/USpringDocs/wiki/Rotator)
* [Scaler](https://github.com/anueves1/USpringDocs/wiki/Scaler)

The job these components have is to process a velocity that is given to them, and apply spring physics to whatever object they're assigned to. The way they do this is by using [Hooke's Law](https://en.wikipedia.org/wiki/Hooke%27s_law) on the corresponding property of the objects transform.

The properties each of these components change are the reason why the component's are named the way they are. Just for the sake of clarifying, here is what property each component acts on : 
* Translator - Position
* Rotator - Rotation
* Scaler - Scale

For your springed objects, you are able to use a combination of these components, or just a single one, this will allow you to achieve your desired results. 

Each of these components contains a set of variables that allow for the easy tweaking of the result, you can check what these values are and what they do in the **Samples** folder of the project, or, you can also go to each of the components Wiki page.
