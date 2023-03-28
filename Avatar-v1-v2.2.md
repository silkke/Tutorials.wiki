# Avatar v1/v2.2

## A/ Topology

### Body
<img width="60%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_body_topo.jpg">

### Face
<img width="45%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_face_topo.jpg">


## B/ Rig

#### Avatar v2 Face rig
<img width="20%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatar_v2_face_rig.jpg">

#### Hands rig
<img width="50%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_hands_rig.jpg">

## C/ Avatar v2 morph
<img width="50%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_morph.jpg">

#### Unity morph

All morph / shape key can be found on the "Body" object in Unity where the **"SkinnedMeshRenderer"** is.

- There is **52 face morph** made on purpose for the mocap face.
- There is **38 jcm morph** made to be use with body bones rotation to improve mesh deformation

<p align="left">
<img width="30%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/morph_body_01_unity.png">
<img width="20%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/morph_body_02_unity.png">
</p>


You can use morph in different ways:

#### By creating an animation:

- Create an animator controller
- Add a new layer to it
- Set this settings to new layer:
     - Weight: 1
     - Mask: Face_mask
     - Blending: Additive

- Create the animation with the **Windows -> Animation -> Animation** window
- Put the animation in the animator controller

<img width="70%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/animation_panel_unity.png">


#### By script

- You can call **GetComponent<SkinnedMeshRenderer>().SetBlendShapeWeight(int index, float value);** on the SkinnedMeshRenderer object. ("Body" the avatars)
   - index: morph index from the list
   - value: value of the morph [0:100]
