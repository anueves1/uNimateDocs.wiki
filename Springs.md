## What are they?

Springs are components that allow you to add forces to GameObjects and have them react in different manners based on the values you've given them.

The Spring components that _uNimate_ uses are the **Translator**, **Rotator** and **Scaler**. Each and every one of these components has the same values that you can tweak, these values are:

* **Stiffness :** Determines how rigidly the spring for the desired property will behave. The smaller the value, the more rigid it will be, and if the value is set to 1, the velocity added to the component will never reset, thus effectively not acting like a spring.

* **Damping :** Determines the amount of velocity as the property approaches its rest state (Initial value), that is to say, it determines how smoothly the object will go back to its initial value. The smaller this value is, the smoother it will be, and if set to 0, the spring won't work.

There is however another field that the component has, and that is the **Constraint**, this value will determine the maximum movement that can be applied to an object. It is useful in cases where you will be constantly applying forces, but want to make sure it doesn't go above a certain value.

## API ? 

Every component has a couple of very important functions that are used when dealing with the 
asset : 

* **AddVelocity(float3 value) :** This is the most important function, it allows you to add a specific velocity. It takes in a float3 as an argument, this will be the value of the velocity that you will be adding.

* **UpdateStiffness(float value) :** This function allows you to update the stiffness of a specific component at runtime, this is very useful when wanting to have different effects while still using the same component.

* **UpdateDamping(float value) :** This function allows you to update the damping of a specific component at runtime, this is very useful when wanting to have different effects while still using the same component.

* **UpdateConstraint(float value) :** This function allows you to update the constraint of a specific component at runtime, this is very useful when wanting to have different effects while still using the same component.

* **UpdateSettings(float stiffness, float damping, float constraint = 0) :** This function allows you to update all of the settings of a specific component at runtime, this is very useful when wanting to have different effects while still using the same component.