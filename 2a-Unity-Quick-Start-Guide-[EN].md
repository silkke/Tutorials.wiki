# silkke Connect - Quick Start Guide

##  Step 1 : Import the [.unitypackage](https://github.com/silkke/SilkkeConnectUnity3D) file into Unity

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_importPackage.jpg)

## Step 2 : Fill the fields in the AppConfigurationData file

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_appConfigFile_0.jpg)

- You will find the client ID and secret ID of your application in your developer space (cf image 3)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_appConfigFile_1.jpg)

## Step 3 : Add connector scenes into Unity build settings

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_build_settings.jpg)

- The Avatar will be instantiated in 'Demo' scene. 
- You can change the next scene id to load in 'UI' - 'UIManager' script.
- You can also choose the orientation of the screen (in the case of a mobile build) that you want to have on your scene.

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_loginSettings.jpg)

## Step 4 : Start scene

### 1 - Start from **Login** scene

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_loginScene.jpg)

- If you have Avatars, sign in with your [silkke.net](https://silkke.net/login) account ( **Not your developer account** ) to use them.

- If you do not have Avatars. Click on 'Offline' to use the generic Avatar.

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_defaultAvatar.jpg)

### 2 - Start from **Figuration** scene

- Go directly on the 'Figuration' scene
- The interesting script here is the 'FigurationInitializer' (you can edit it as you want)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_figuration.jpg)

- If you have entered your application ids and respected the [Figuration](https://github.com/silkke/Tutorials/wiki/3-Silkke-Figuration-%5BEN%5D) tutorial, you will get your available Avatars.

Now you can develop around the Avatar.

### - END -