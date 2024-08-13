##   Reference your application.

- Login to [developer.silkke.net](https://developer.silkke.net) and create an account if you need one.
- "Create new application", set the name and validate.

You will have this new application added to "application" with details.

##   Setup your account to silkke connect.

1 : Download our [Unreal Engine 5 project](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/silkkeconnect_5_3_UE.zip)

2 : From your account on [developer.silkke.net](https://developer.silkke.net), copy the **client_id** and **secret_id**.

![Group 182 (1)](https://github.com/user-attachments/assets/4f2d3224-215a-465e-becb-da5e4e8331bd)

3 : Go to "Content/Silkke/silkkeconnect", open "ST_App_IDs", paste the **client_id** and **secret_id**.

![Group 4](https://github.com/user-attachments/assets/89766c5a-db55-4d37-bc4c-fa3d76c9aaa6)

4 : Migrate the "silkke" folder into your project.


##   Setup your UE project.

### Requirements


- Available platforms: ** Windows**

- Unreal Engine minimum version: **5.3**

- "use IoStore" enable.

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/use_iostore.png)

- Plugins to enable (**Edit menu -> Plugins**):

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_ControlRig.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_PakLoading.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_VaRest.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/ue_plugin_WebBrowser.jpg)
![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/plugin_5.png)

- [Advance features to setup characters in your scene](https://github.com/silkke/Tutorials/wiki/Retargeting)


## Give access to our digital human to connect into your app.

The only way to get a digital human into your project is to login from a silkke account. To enable this features you need to build the project.

 - "Platforms" -> "Windows" -> "Package Project"

<p align="left">
  <img src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE/Quick_Start_Guide/build_project.png">
</p>

- To preview scene you can connect with DevPartners@silkke.com / MP : Devpartners.

![Group 183](https://github.com/user-attachments/assets/f7c3c6c2-8b30-41bc-a72b-d60489cf9926)
