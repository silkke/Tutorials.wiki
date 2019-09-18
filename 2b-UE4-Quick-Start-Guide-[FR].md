## silkke connect - Quick Start Guide

<p align="center">
  <img width="256" height="256" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/ue4_logo.png">
</p>

## Pré-requis:

* Version minimum d'Unreal Engine 4 : **4.22**

* Vérifier la présence des plugins suivants (**Edit -> Plugins**):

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

- Nos Avatars ne sont disponibles actuellement que sur les platforms suivantes :

&emsp; **- Editeur**

&emsp; **- Windows**

## Étape 1 : Utiliser le SilkkeConnector_UE4

Pour intégrer le connecteur silkke dans votre projet:

**A)**
- Copier/coller le dossier **SilkkeConnector/** dans votre dossier **MyProject/Content/**
- Copier/coller le dossier **SilkkePak/** dans votre dossier **MyProject/Plugins/** (si le dossier n'existe pas, créer le)

**B)**
- Relancer votre projet, une demande de recompilation du plugin SilkkePak va vous être demandée, cliquer sur 'oui'.

<p align="center">
  <img width="258" height="131" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_recompileSilkkePak.png">

**C)**
- Activer les 4 plugins précédents: **ControlRig - Low Entry - Extended Standard Library - VaREST - WebBrowser**

- Ouvrir la ‘_String Table_’ **AppConfigurationData**

<p align="center">
  <img width="574" height="203" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_2.png">
</p>

- Y mettre vos identifiants d’application (récupérés sur **developer.silkke.net**)

<p align="center">
  <img width="379" height="111" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_3.png">
</p>

## Étape 2 : Récupérer les Avatars

Pour pouvoir récupérer les Avatars, il vous faudra avoir sur votre scène le blueprint ‘**SilkkeAPI**’. C’est celui-ci qui vous permettra de faire diverses opérations avec notre API.

### En passant par la scène de login :

Dans le “LevelBlueprint” de votre scène (exemple de la scène démo), dans ‘Event BeginPlay’, l’avatar présent dans la sauvegarde ‘AvatarList’ sera instancié.

<p align="center">
  <img width="1056" height="299" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_4.png">
</p>

<p align="center">
  <img width="211" height="203" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_5.png">
</p>

Pour modifier la scène qui suit celle de login, changer le nom du niveau à charger dans le widget “**AvatarPanel_W**”

### Récupérer ses figurants :

**- /!\ Suivre le tutoriel sur l'ajout de** [Figurants](https://github.com/silkke/Tutorials/wiki/3-Silkke-Figuration-%5BFR%5D)

Pour récupérer la liste des figurants sur votre compte, il vous faudra récupérer le ‘**SilkkeAPI**’ présent sur votre scène et l’initialiser (fonction **initSilkkeAPI**).

Il vous faudra appeler la fonction ‘**GetFigurantRequest**’ de ‘**SilkkeAPI**’ puis bind les events ‘**OnAvatarLoaded**’ ou ‘**OnAllAvatarLoaded**’ pour récupérer les Avatars et les instanciés. (suivre l’exemple du levelblueprint)

<p align="center">
  <img width="809" height="421" src="http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUE4/Quick_Start_Guide/image_6.png">
</p>

Tous les Avatars seront instanciés et placés sur le ‘Spawn’ passé en paramètre OU sur les “spawns” précisés dans la liste ‘**AvatarSpawn**’. 
La liste en sortie de la fonction ‘**InstantiateAvatar**’ représente les Avatars instanciés sur votre scène et peut donc être modifiée.

