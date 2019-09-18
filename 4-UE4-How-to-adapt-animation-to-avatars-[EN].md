<p align="center">
  <img width="256" height="256" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/0_ue4_logo_x256.png">
</p>


# UE4 - How to adapt animation to silkke avatars

### Requirements:

- UE4 minimum version: **4.22.0**
- Add <b>‘ControlRig’</b> plugin to your project. (**Edit -> Plugins**)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/1_plugin_controlRig.png)

### Mixamo example:

1. Go on [Mixamo](https://www.mixamo.com) and download an animation

<p align="center">
  <img src="http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/3_mixamo.jpg">
</p>

2. Import the animation to your UE4 project
- Open skeleton window
- Set skeleton tree like this:
<br /> &ensp; - Hips / Root = <b>Animation</b>
<br /> &ensp; - Spine = <b>Animation Scaled</b>
<br /> &ensp; - All other bones = <b>Skeleton</b>

<p align="center">
  <img width="337" height="641" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/2_skeletonTree_win.jpg">
</p>

Open ‘**RetargetManager**’ window, **select Rig -> Humanoid** and assign skeleton bones. 

In the actual project you can load the ‘_Mixamo_BoneMapping_’, it contain the actual mixamo skeleton hierarchie.

<p align="center"><img width="337" height="641" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/3_retargetManager_win.jpg"></p>


4. After all these settings, you will be able to:
<br /> &ensp; - Right click on the animation
<br /> &ensp; - **Retarget Anim Assets**
<br /> &ensp; - **Duplicate Anim Assets and Retarget**

<p align="center"><img width="326" height="491" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/4_retargetAnimation.png"></p>

Select **‘Silkke_CTRL_Avatar_Skeleton_Double’** and click **‘retarget’**, this is our base skeleton.

<p align="center"><img width="635" height="329" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/5_retargetSkeletonAssignation.png"></p>

If one of the model doesn’t appear in the **[Source]** or **[Target]** window, open the animation, go in ‘Preview Scene Settings’ panel and click ‘Apply To Asset’ in the Mesh part in order to have a ‘Preview Mesh’.

### Basic principle:

<p align="center"><img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/6_RetargetPrinciple.png"></p>

**Skeleton A**: Generic skeleton, used as a basis for all animations. Can be the target of a retargeting in unreal to use other animation sources (mixamo, epic store, motion capture...). This skeleton does not deform any geometry, it serves as a controller.

**Skeleton B**: Deformation skeleton, it corresponds to the proportions of the avatar. It is used to deform geometry. This is the skeleton we currently have in our avatars.

The animation avatar (basic in the application) and the imported avatar (loaded at the runtime) both have a strictly identical **"skeleton A"**. Using the first method, the imported avatar can directly use the animations of the **"skeleton A"**. Then, using the "control Rig", the **"skeleton A"** will guide the **"skeleton B"**. The Control Rig will convert the animation to fit the proportion of the **“skeleton B”**.

Animation blueprint:

<p align="center"><img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/7_BP_Animation.jpg"></p>

<p align="center">Animation BP_Mixamo</p>

In the animation blueprint, add the **ControlRig** and specify its "DoubleSkeleton_CR" class, which is the controlRig corresponding to our basic avatar.

<p align="center"><img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/8_controlRig_assign.png"></p>

It is possible with this technique, to retarget any animation on silkke avatars.