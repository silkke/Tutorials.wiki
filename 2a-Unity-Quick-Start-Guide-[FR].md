# silkke Connect - Quick Start Guide

## Étape 1 : Importez dans Unity le [.unitypackage](https://github.com/silkke/SilkkeConnectUnity3D) fourni

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_importPackage.jpg)

## Étape 2 : Renseignez les champs du fichier AppConfigurationData

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_appConfigFile_0.jpg)

- Vous trouverez le Client ID et le Secret ID de votre application dans votre espace développeur (cf image 3)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_appConfigFile_1.jpg)

## Étape 3 : Ajoutez les scènes du connecteur dans les "build settings"

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_build_settings.jpg)

- L’Avatar sera instancié sur la scène 'Demo'. 
- Vous pouvez changer l'id de la scène qui suit celle du login via le script 'UIManager' sur le GameObject 'UI'.
- Vous pouvez aussi choisir l'orientation de l'écran (dans le cas d'un build mobile) que vous souhaitez avoir sur votre scène.

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_loginSettings.jpg)

## Étape 4 : Lancez la scène

### 1 - Commencez depuis la scène **Login**

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_loginScene.jpg)

- Si vous avez des Avatars, connectez-vous avec votre compte [silkke.net](https://silkke.net/login) (**pas votre compte développeur**) pour les utiliser.

- Si vous n’avez pas d’Avatar, cliquez sur 'Offline' pour utiliser l'Avatar générique.

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_defaultAvatar.jpg)

### 2 - Commencez depuis la scène **Figuration**

- Allez directement sur la scène 'Figuration'.
- Le script d'intérêt ici est le 'FigurationInitializer'. (vous pouvez l'éditer comme bon vous semble)

![](http://s3-eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke_net_figuration.jpg)

- Si vous avez entré les ids de votre application et respecter le tutoriel de [Figuration](https://github.com/silkke/Tutorials/wiki/3-Silkke-Figuration-%5BFR%5D), vous allez récupérer les Avatars disponible.

Maintenant vous pouvez développer autour de l‘Avatar.

### - FIN -