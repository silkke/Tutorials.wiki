## silkke connect - Quick Start Guide

<p align="center">
  <img width="20%" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/ue5_logo_02.png">
</p>

## Requirements:

* Unreal Engine **silkkeconnect** project: [here](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE.zip)

* Unreal Engine minimum version: **5.0**

* Check the presence of the following plugins (**Edit -> Plugins**):

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_ControlRig.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_PakLoading.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_VaRest.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_WebBrowser.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/plugin_5.png)

- Our Avatars are actually available only on these platforms:

&emsp; **- Editor**

&emsp; **- Windows**

You can merge YOUR project to this one or merge THIS one to yours by right click + migrate on one of your folder

This project is using **'ThirdPerson'** UE4 animations.

## Step 1 : Use the silkkeconnect UE

To integrate the silkke connector into your project:

- Activate the 4 previous plugins: **ControlRig - SilkkeTools - VaREST - WebBrowser**

- On "Login" scene, set the **client_id** and **secret_id** in the blueprint.

<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/silkkeAPI_init.png">
</p>

## Step 2: Retrieve Avatars

To be able to retrieve the Avatars, you will need to have the blueprint "**SilkkeAPI**" on your scene. This is the one that will allow you to do various operations with our API.

All the process to instantiate Avatars are in the LevelBlueprint of Demo and Figuration scenes

### Through the login scene:

- In the login scene, you will have to chose the avatar you want, it will be saved and initialized in the next scene "Demo"
- The initialization will operate in the "Demo_Manager" Blueprint in the "Demo" scene.
- The avatar will spawn on the "BP_Spawn" in scene