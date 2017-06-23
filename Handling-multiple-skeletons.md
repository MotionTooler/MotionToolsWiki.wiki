This section explains how to use the MotionTools window while working with multiple skeletons at once.

>Note: _Make sure you followed the tutorial on [how to properly import a model](Importing-skeletons) into Unity, before starting with this tutorial._

## Target Objects
The MotionTools window, which can be found in the menubar under 'Neuron/Motion Tools' contains a list of all the currently selected humanoid models in the scene. An entry in this list consists out of 4 parts:

![Target Objects](./img/handling-multiple-skeletons/TargetObjects.png)

1. A checkbox which indicates whether functions used in the MotionTools tab will be applied on this model.
2. The object/model to which this entry corresponds.
3. The [layer](https://docs.unity3d.com/Manual/Layers.html) in which this model functions.
4. A button to deselect the model in Unity, removing it from the list.

Above the list three buttons can be found:
- _Select all_: check all the boxes in '1', so that every function will now be applied upon all the selected objects.
- _Deselect all_: removes checks from all the boxes in '1', functions will have no effect.
- _Invert selection_: Inverts the selections in '1'.

## Applying functions
It is mentioned before, but the MotionTools window allows its functions to be applied on multiple models at once. When you want to apply a function to a certain model, make sure that the model is selected in Unity and shows up in the list (if it does not, make sure you [imported the model right](Importing-skeletons)). Furthermore the checkbox in front of the entry of this model in the lest should be checked.
