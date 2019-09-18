<p align="center">
  <img width="256" height="256" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/0_ue4_logo_x256.png">
</p>


# UE4 - Adapter des animations aux avatars silkke

### Pré-requis:

- Version minimum d’UE4: **4.22.0**
- Ajouter le plugin ‘**ControlRig**’ à votre projet. (**Edit -> Plugins**)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/1_plugin_controlRig.png)

### Exemple Mixamo:

1. Allez sur [Mixamo](https://www.mixamo.com) et téléchargez une animation.

<p align="center">
  <img src="http://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/3_mixamo.jpg">
</p>

2. Importez l'animation dans votre projet UE4
- Ouvrez la fenêtre de configuration du squelette
- Configurez le squelette comme ceci:
<br /> &ensp; - Hips / Root = <b>Animation</b>
<br /> &ensp; - Spine = <b>Animation Scaled</b>
<br /> &ensp; - Tous les autres os = <b>Skeleton</b>

<p align="center">
  <img width="337" height="641" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/2_skeletonTree_win.jpg">
</p>

Allez dans l’onglet <b>‘RetargetManager’</b>, <b>select Rig -> Humanoid</b> et assignez les os du squelette correspondant aux os sources. 

Dans le projet actuel, vous pouvez charger le ‘_Mixamo_BoneMapping_’, il contient la hiérarchie correspondant à mixamo.

<p align="center"><img width="337" height="641" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/3_retargetManager_win.jpg"></p>

4. Après cette configuration vous pourrez:
- Click droit sur l’animation
- <b>‘Retarget Anim Assets’</b>
- <b>‘Duplicate Anim Assets and Retarget’</b>

<p align="center"><img width="326" height="491" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/4_retargetAnimation.png"></p>

Sélectionnez <b>‘Silkke_CTRL_Avatar_Skeleton_Double’</b> et cliquer sur <b>‘retarget’</b>, c’est notre squelette de base.

<p align="center"><img width="635" height="329" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/5_retargetSkeletonAssignation.png"></p>

Si un des modèles n’apparaît pas dans une des fenêtres <b>[Source]</b> ou <b>[Target]</b>, ouvrez l’animation, allez dans l’onglet ‘Preview Scene Settings’ et cliquer sur ‘Apply To Asset’ dans la partie ‘Mesh’ de façon à avoir un ‘Preview Mesh’. Vous pouvez ensuite recommencer le retarget.

### Principe de base :

<p align="center"><img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/6_RetargetPrinciple.png"></p>

**Squelette A** : Squelette générique, servant de base à toute animation. Peut être la cible d’un retargeting dans Unreal pour utiliser d’autre sources d’animations ( mixamo, epic store, motion capture …). Ce squelette ne déforme aucune géométrie, il sert de contrôleur.

**Squelette B** : Squelette de déformation, il correspond aux proportions de l’avatar. Il sert à déformer la géométrie. C’est le squelette que nous avons actuellement dans nos avatars.

L’avatar d’animation (de base dans l’application) et l’avatar importé (chargé au runtime) ont tout les deux un **‘squelette A’** strictement identique. A l’aide de la première méthode, l’avatar importé peut directement utiliser les animations du **‘squelette A’**. Puis, à l’aide du ‘control Rig’, le **‘squelette A’** va guider le **‘squelette B’**. Le Control Rig va convertir l’animation pour qu’elle s’adapte au proportion du **‘squelette B’**.

Animation blueprint:

<p align="center"><img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/7_BP_Animation.jpg"></p>

<p align="center">Animation BP_Mixamo</p>

Dans le blueprint d'animation, ajouter le **ControlRig** et spécifier sa classe "DoubleSkeleton_CR", qui est le controlRig correspondant à notre avatar de base.

<p align="center"><img src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/8_controlRig_assign.png"></p>

Il est possible avec cette technique de ‘retarget’ n’importe quelle animation sur les avatars silkke.