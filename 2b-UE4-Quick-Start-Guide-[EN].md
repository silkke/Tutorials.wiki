## silkke connect - Quick Start Guide

<p align="center">
  <img width="256" height="256" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/ue4_logo.png">
</p>

## Requirements:

* Unreal Engine 4 minimum version: **4.22**

* Check the presence of the following plugins (**Edit -> Plugins**):

&emsp; &emsp; - [ControlRig](https://docs.unrealengine.com/en-US/Engine/Animation/ControlRig/index.html)

&emsp; &emsp; - [SilkkePak](https://github.com/silkke/SilkkeConnectUE4) (Silkke plugin)

&emsp; &emsp; - [Low Entry - Extended Standard Library](https://www.unrealengine.com/marketplace/en-US/slug/low-entry-extended-standard-library)

&emsp; &emsp; - [VaREST](https://www.unrealengine.com/marketplace/en-US/slug/varest-plugin)

&emsp; &emsp; - [WebBrowser](https://docs.unrealengine.com/en-US/Engine/UMG/UserGuide/WidgetTypeReference/WebBrowser/index.html)

![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_0.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_1.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_2.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_3.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_4.jpg)

- Our Avatars are actually available only on these platforms:

&emsp; **- Editor**

&emsp; **- Windows**

## Step 1 : Use the SilkkeConnector_UE4

To integrate the silkke connector into your project:

**A)**
- Copy/paste the **SilkkeConnector/** folder into your **MyProject/Content/** folder.
- Copy/paste the **SilkkePak/** folder into your **MyProject/Plugins/** folder (create it if it doesn't exist).

**B)**
- Restart your project, it will ask you to recompile SilkkePak, click 'yes'.

<p align="center">
  <img width="258" height="131" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_recompileSilkkePak.png">

**C)**
- Activate the 4 previous plugins: **ControlRig - Low Entry - Extended Standard Library - VaREST - WebBrowser**

Open the ‘_String Table_’ **AppConfigurationData**

<p align="center">
  <img width="574" height="203" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_2.png">
</p>

Put your application IDs in it (retrieve on **developer.silkke.net**)

<p align="center">
  <img width="379" height="111" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_3.png">
</p>

## Step 2: Retrieve Avatars

To be able to retrieve the Avatars, you will need to have the blueprint "**SilkkeAPI**" on your scene. This is the one that will allow you to do various operations with our API.

### Through the login scene:

In the "LevelBlueprint" of your scene (example of the demo scene), in "Event BeginPlay", the Avatar present in the save "AvatarList" will be instantiated.

<p align="center">
  <img width="1056" height="299" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_4.png">
</p>

<p align="center">
  <img width="211" height="203" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_5.png">
</p>

To change the scene after the login scene, change the name of the level to be loaded in the "**AvatarPanel_W**" widget

### Recover his extra characters:

**- /!\ Do the tutorial on adding** [extras](https://github.com/silkke/Tutorials/wiki/3-Silkke-Figuration-%5BEN%5D)

To retrieve the list of extras on your account, you will need to retrieve the "**SilkkeAPI**" present on your scene and initialize it (**initSilkkeAPI **function).

You will need to call the function "**GetFigurantRequest**" of "**SilkkeAPI**" then bind the events "**OnAvatarLoaded**" or "**OnAllAvatarLoaded**" to retrieve the Avatars and instantiate them. (follow the example of the levelblueprint)

<p align="center">
  <img width="809" height="421" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_6.png">
</p>

All Avatars will be instantiated and placed on the'Spawn' pass as a parameter OR on the 'spawns' specified in the '**avatarSpawn**' list. 
The output list of the "**InstantiateAvatar**" function represents the Avatars instantiated on your scene and can therefore be modified. 

