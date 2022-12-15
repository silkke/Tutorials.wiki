## silkke connect - Quick Start Guide

<p align="center">
  <img width="20%" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/ue5_logo_02.png">
</p>

## Requirements:

* Unreal Engine **Silkke Connect** project: https://github.com/silkke/SilkkeConnectUE4

* Unreal Engine 4 version: **4.25.1**

* Check the presence of the following plugins (**Edit -> Plugins**):

&emsp; &emsp; - [ControlRig](https://docs.unrealengine.com/en-US/Engine/Animation/ControlRig/index.html)

&emsp; &emsp; - [PakUtilities](https://github.com/silkke/SilkkeConnectUE4) (Silkke plugin)

&emsp; &emsp; - [Low Entry - Extended Standard Library](https://www.unrealengine.com/marketplace/en-US/slug/low-entry-extended-standard-library)

&emsp; &emsp; - [VaREST](https://www.unrealengine.com/marketplace/en-US/slug/varest-plugin)

&emsp; &emsp; - [WebBrowser](https://docs.unrealengine.com/en-US/Engine/UMG/UserGuide/WidgetTypeReference/WebBrowser/index.html)

![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_0.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_1.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_2.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_3.jpg)
![](http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/plugin_4.jpg)

- Our Avatars are actually available only on these platforms:

&emsp; **- Editor**

&emsp; **- Windows**

&emsp; **- Android**

&emsp; **- iOS**

You can actually merge YOUR project to this one or merge THIS one to yours by right click + migrate on one of your folder

This project is using **'ThirdPerson'** UE4 animations.

## Step 1 : Use the silkkeconnect UE

To integrate the silkke connector into your project:

- Activate the 4 previous plugins: **ControlRig - Low Entry - Extended Standard Library - VaREST - WebBrowser**

- Open the **'SilkkeAPI'** blueprint in SilkkeConnector/Blueprints/ and write your **client_id** and **client_secret_id** in the 'Init Silkke API' function. ([Get your identifiants](https://github.com/silkke/Tutorials/wiki/1---Developer-registration-%5BEN%5D))

<p align="center">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_init_SilkkeAPI.png">
</p>

## Step 2: Retrieve Avatars

To be able to retrieve the Avatars, you will need to have the blueprint "**SilkkeAPI**" on your scene. This is the one that will allow you to do various operations with our API.

All the process to instantiate Avatars are in the LevelBlueprint of Demo and Figuration scenes

### Through the login scene:

In the "LevelBlueprint" of your scene (example of the Demo scene), in "Event BeginPlay", the Avatar present in the save "SilkkeAvatar" will be instantiated. (previously selected one from Login page)

<a align="center" href="https://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_4.png" target="_blank">
  <img src="https://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_4.png" />
</a>

<p align="center">
  <img width="376" height="317" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_5.png">
</p>

To change the scene after the login scene, change the name of the level to be loaded in the "**AvatarPanel_W**" widget

### Recover his extra characters:

**- /!\ Do the tutorial on adding** [extras](https://github.com/silkke/Tutorials/wiki/3-Silkke-Figuration-%5BEN%5D)

To retrieve the list of extras on your account, you will need to retrieve the "**SilkkeAPI**" present on your scene.

In the example scene 'Figuration' in the LevelBlueprint, you have all the things needed to get and instantiate extras avatars.

The Avatars load is made in 2 times:
1. Load your avatar or default one
2. Load all other figurants

<p align="center">
  <img width="809" height="421" src="https://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_7.png">
</p>

<p align="center">
  <img width="809" height="421" src="https://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_6.png">
</p>

All Avatars will be instantiated and placed on a random spawn point get by 'GetRandomSpawnPoint' function. (All 'PlayerStart' on scene)

