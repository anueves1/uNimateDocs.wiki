## What is it ? 

The _Rotator_ is a component that allows the addition of spring physics to an entity's rotation, the way it does this is by taking a velocity and using it to calculate the desired result. In the case of this specific component, the result will always be applied to the rotation of the entity it acts on.

A _Rotator_ has two main fields that you can tweak :
* **Stiffness :** Determines how rigidly the rotation will behave. The smaller the value, the more rigid it will be, and if the value is set to 1, the velocity added to the component will never reset, thus effectively not acting like a spring.

* **Damping :** Determines the amount of velocity as the object approaches its rest state, that is to say, it determines how smooth the object will go back to its initial rotation. The smaller this value is, the smoother it will be, and if set to 0, the spring won't work.

There is however another field that the component has, and that is the **Constraint**, this value will determine the maximum velocity that can be applied to an object. It is useful in cases where you will be constantly applying velocity, but want to make sure it doesn't go above a certain value.

## API ? 

The _Rotator_ component has a couple of very important functions that are used when dealing with the asset : 

* **AddVelocity() :** This is the most important function, and all three of the main components of USpring have it, it is the function that allows you to add a specific velocity to the components.

