# silkke Connect - Quick Start Guide

## Étape 0 : Pré-requis

Avec l'évolution de Unity, nous avons maintenant 3 "modes" de disponibles:
* **Legacy** - Standard
* **URP**    - Universal Render Pipeline (standalone / mobile / ...)
* **HDRP**   - High Definition Render Pipeline (standalone / ...)


Pour une utilisation optimale de nos avatars, passer votre projet en **URP** est conseillé. Notamment pour l'utilisation du shader des yeux fourni dans le projet.

Cela se fait simplement en allant dans **Windows -> Package manager -> Packages: Unity Registry** et en y ajoutant le module souhaité.
* **Universal RP**
* **High Definition RP**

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

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/silkke%20-%20unity%20-%20login%20page.jpg)

- Si vous avez des Avatars, connectez-vous avec votre compte [silkke.net](https://silkke.net/login) (**pas votre compte développeur**) pour les utiliser.

- Si vous n’avez pas d’Avatar, cliquez sur **'Démonstration'** pour utiliser l'Avatar générique.

![](https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/Quick_Start_Guide_Unity/default_avatar_unity.png)

Maintenant vous pouvez développer autour de l‘Avatar.

## Initialisation de l'avatar

- L'avatar est instancié lors de sa sélection dans la scène de sélection de l'avatar, il sera désactivé et mis en persistent (toujours présent même lors de switch de scène)
- Cet avatar (GameObject) est récupérable via **Session.player_bundle.avatar**
- Arrivé sur la scène "Demo", le script "Demo_GM" sur l'objet "GameManager" va:
     - Activer l'avatar précédemment instancier
     - Assigner son spawn (location / rotation) si celui-ci est assigné sur Demo_GM
     - Assigner l'animator
     - Set l'avatar comme point cible de la caméra dans le script OrbitCamera fourni

Les matériaux propres à l'avatar sont dans le dossier **silkkeconnect/Resources/v2_2**. Ils sont bien sûr configurables selon le besoin notamment celui des yeux.

### - FIN -