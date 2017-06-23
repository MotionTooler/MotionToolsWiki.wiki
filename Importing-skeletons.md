this sections provides a simple tutorial on how to import your own humanoid models and prepare them for use with our software.

## Obtaining humanoid models

Humanoid models can be obtained from many places. Thousands of ready-to-use models can be found bought/downloaded from online 3D market places like [TuboSquid](https://www.turbosquid.com/) or the [Unity Asset Store](http://unity3d.com/unity/asset-store/?_ga=2.243122565.682446753.1498028851-523523839.1493196210). Other software like Autodesks [Character Generator](https://charactergenerator.autodesk.com/) lets you create your own rigged 3D model within minutes. Real enthousiasts can follow [this](https://docs.unity3d.com/Manual/Preparingacharacterfromscratch.html) tutorial provided by Unity to create their own models from scratch.

>**Important:** _Make sure that your models are of the FBX (.fbx) format._

## Importing skeletons into Unity
Now that you have obtained a rigged model, we should import it into a Unity project. There are two ways to do this:
1. Drag your model (.fbx) into the Unity editor and drop it somewhere in your Assets folder.
![Dragging Model](./img/importing-skeletons/DraggingModel.gif)

2. Right click an Asset folder and select 'Import New Asset', navigate to the location of the model, select the .fbx file of your model and press 'import'.
![Import New Asset](./img/importing-skeletons/ImportNewAssets.png)

## Rigging the model
To make sure our software works with the imported model it should be properly rigged:
- Select the model in the assets folder.
- In the inspector screen of the model select the 'Rig' tab.
- Set the 'Animation Type' of the rig to 'Humanoid' and press 'Apply'.

![Rig type](./img/importing-skeletons/RigModel.png)

The model is now ready to be used with the MotionTools software.
