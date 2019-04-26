## What is it ? 

The _TransformCopy_ is a very simple utility component that allows the object it is placed on to copy the Transform values of another GameObject's children. This is useful for keeping the hierarchy clean. A good example of its usage can be seen in the **First Person** demo, where it is used in order to decouple the Springs that are applied to the camera and the weapon from the main hierarchy. 

There is only one thing that can be edited in this component, and that is the index the object from which we will copy the transform values, this index corresponds to the index it has within the main objects' parent hirearchy.

## API ? 

There is no function that needs to be accessed publicly for this component.