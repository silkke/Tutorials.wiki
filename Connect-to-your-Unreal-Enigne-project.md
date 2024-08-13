##   Reference your application.

- Login to [developer.silkke.net](https://developer.silkke.net) and create an account if you need one.
- "Create new application", set the name and validate.

You will have this new application added to "application" with details.


<p align="center">
  <img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_createApp_EN.png">
</p>

* Fill out at least the required fields of the form:
     * Application name
     * Category
     * Platforms (On which platform your app. will be build)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_createApp_2.jpg)

- You will need the information circled in red below for the step 3. (only visible once application created)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_IDs.jpg)

## Tutorials

* [UNREAL ENGINE](https://github.com/silkke/Tutorials/wiki/Quick-Start-Guide-UE-%F0%9F%91%80)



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

- Set your **client_id** and **secret_id** in /Game/Silkke/silkkeconnect/ST_App_IDs file (you can copy it from your developper application registration on silkke.net)

<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/silkkeAPI_file_configuration.png">
</p>

* The basemesh and also some avatars are available for testing.

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/avatars_available.png)


- NONE: nothing will happen on start.
- LOGIN: this will spawn the login UI from where you can get avatars from user account.
- FIGURATION: NOT AVAILABLE - this mode allows you to obtain all the avatars authorized on this application.

## 2: How it work?

<img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/silkkecocnnect_how.jpg" width=80% height=80%>

## 3: Build your project

To build your project on windows platform:
 - Click on "Platforms" -> "Windows" -> "Package Project"

<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/build_project.png">
</p>