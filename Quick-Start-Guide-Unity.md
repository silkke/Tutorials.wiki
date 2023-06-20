## silkke connect - Quick Start Guide

<p align="center">
  <img width="20%" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/unity_logo_02.png">
</p>

## Step 0 : Pre-requisites /!\



### A. Project render modes

With the evolution of Unity, we now have 3 "modes" available:
* **Legacy** - Standard
* **URP**    - Universal Render Pipeline (standalone / mobile / ...)
* **HDRP**   - High Definition Render Pipeline (standalone / ...)

For an optimal use of our avatars, it is recommended to use **URP**. In particular for the use of the eyes shader provided in the project.

This is done simply by going to **Windows -> Package manager -> Packages: Unity Registry** and adding the desired module.
* **Universal RP**
* **High Definition RP**


### B. .NET Error

If you have a .NET error with the plugin _**WAK**_, go in your **Project Settings -> Player -> Api Compatibility Level -> .NET Framework**

<img width="40%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/Quick_Start_Guide_Unity/projectSettings_Player_NET_Framework.png">

### C. Project Render Pipeline

Set the project render pipeline settings in **Project Settings -> Graphics -> Scriptable Render Pipeline Settings -> Add our "Universal RP-High Quality"** or create a new one.

<img width="40%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/Quick_Start_Guide_Unity/projectSettings_Graphics_RenderPipeline.png">

Set the URP Global Settings if not assigned. Go in **Project Settings -> Graphics/URP Global Settings -> Add our "UniversalRenderPipelineGlobaleSettings"** or create a new one.

<img width="40%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/Quick_Start_Guide_Unity/projectSettings_Graphics_URP_RenderPipeline.png">


##  Step 1 : Import the [.unitypackage](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/silkkeconnect_2_3_Unity.zip) file into Unity

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_importPackage.jpg)

## Step 2 : Fill the fields in the AppConfigurationData file

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_appConfigFile_0.jpg)

- You will find the client ID and secret ID of your application in your [developer space](https://github.com/silkke/Tutorials/wiki/Developer-registration).

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_appConfigFile_1.jpg)

## Step 3 : Add connector scenes into Unity build settings

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_build_settings.jpg)

- The Avatar will be instantiated in 'Demo' scene. 
- You can change the next scene id to load in 'UI' - 'UIManager' script.
- You can also choose the orientation of the screen (in the case of a mobile build) that you want to have on your scene.

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_loginSettings.jpg)

## Step 4 : Start scene

### 1 - Start from **Login** scene

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke%20-%20unity%20-%20login%20page.jpg)

- If you have Avatars, sign in with your [silkke.net](https://silkke.net/login) account ( **Not your developer account** ) to use them.

- If you do not have Avatars. Click on **'Demonstration'** to use the generic Avatar.

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/Quick_Start_Guide_Unity/default_avatar_unity.png)

## Initialization of the avatar

- The avatar is instantiated when it's selected in the avatar selection scene, it will be deactivated and persistent (always present even when switching scene)
- This avatar (GameObject) is recoverable via **Session.player_bundle.avatar**.
- When you arrive on the "Demo" scene, the "Demo_GM" script on the "GameManager" object will:
     - Activate the previously instantiated avatar
     - Assign its spawn (location / rotation) if it is assigned to Demo_GM
     - Assign the animator
     - Set the avatar as the camera target point in the provided OrbitCamera script

The avatar specific materials are in the **silkkeconnect/Resources/Avatars/Materials** folder. They are of course configurable as needed, especially the eyes.


## Avatars v2.3 .fbx for testing

[17882](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/Avatars_Unity/17882_model.fbx)

[19075](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/Avatars_Unity/19075_model.fbx)

- Import the .fbx into your project
- Set his skeleton to "Humanoid"

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/generic_to_humanoid_unity.png)