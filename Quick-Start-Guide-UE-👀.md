# silkke connect - Quick Start Guide

<p align="center">
  <img width="20%" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/ue5_logo_02.png">
</p>

## Requirements:

* Unreal Engine **silkkeconnect** project: [here](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/silkkeconnect_5_3_UE.zip)

* Unreal Engine minimum version: **5.3**

* Check the presence of the following plugins (**Edit -> Plugins**):

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_ControlRig.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_PakLoading.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_VaRest.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_WebBrowser.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/plugin_5.png)

* Also, in your project settings, check if the parameter "use IoStore" is set to True. (By Default, it set to True)

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/use_iostore.png)

/!\ WARNING /!\ our avatars cannot be used via the editor

Available platforms:

&emsp; **- Windows**

## 1 : Use the silkkeconnect UE

- Activate the 4 previous plugins: **ControlRig - SilkkeTools - VaREST - WebBrowser**
- You can merge YOUR project to this one or merge THIS one to yours by right click + migrate on one of your 'Content/' folder
- Set your **client_id** and **secret_id** in /Game/Silkke/silkkeconnect/ST_App_IDs file (you can copy it from your developper application registration on silkke.net)

<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/silkkeAPI_file_configuration.png">
</p>

* The basemesh and also some avatars are available for testing.

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/avatars_available.png)

## 2: Retrieve Avatars

### Through the login scene:

- Open the map "Silkke_LookDev_Dressed"
- Start game
- click on "Identification"
- type your email + password
- select the avatar you want to use
- this selected avatar will be load on existing **BP_Model_Dressed** in scene. 

You can select between 3 modes on the "Demo_Manager" blueprint in scene.
<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/connector_mode.png">
</p>

- NONE: nothing will happen on start.
- LOGIN: this will spawn the login UI from where you can get avatars from user account.
- FIGURATION: NOT AVAILABLE - this mode allows you to obtain all the avatars authorized on this application.

## 3: How it work?

<img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/silkkecocnnect_how.jpg" width=80% height=80%>

When an avatar is selected, we load his .pak file.
From this package, we load:
- Skeletal Mesh
- Body Texture
- Face Texture

With these assets, we initialize the BP_Model_Dressed in scene. All the necessary functions can be found in:
- **Demo_Manager** -> Load and Spawn Avatar
- **Silkke API** -> Set BP Model By ST Avatar

## 4: Build your project

To build your project on windows platform:
 - Click on "Platforms" -> "Windows" -> "Package Project"

<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/build_project.png">
</p>