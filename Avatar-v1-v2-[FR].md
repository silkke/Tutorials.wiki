# Avatar v1/v2

## A/ Topologie

### Corps
<img width="60%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_body_topo.jpg">

### Visages
<img width="45%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_face_topo.jpg">


## B/ Squelette

#### Avatar v2 squelette de visage
<img width="20%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatar_v2_face_rig.jpg">

#### Squelette des mains
<img width="50%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_hands_rig.jpg">

## C/ Avatar v2 morph
<img width="50%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/avatars_morph.jpg">

#### Unity morph

Tous les morphs peuvent être trouvés dans l'objet "Body" dans Unity, où se trouve le "SkinnedMeshRenderer".

- Il y a **52 morph de visage** fait pour la face mocap
- Il y a **38 morph correctifs** fait pour être utiliser en adéquation avec la rotation des bones

<p align="left">
<img width="30%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/morph_body_01_unity.png">
<img width="20%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/morph_body_02_unity.png">
</p>

Vous pouvez utiliser les morph de différentes façons:

#### En créant une animation:

- Créer votre 'animator controller'
- Ajouter une nouvelle "layer" à votre animator
- Lui assigner ces paramètres:
     - Weight: 1
     - Mask: Face_mask
     - Blending: Additive

- Créer l'animation via la fenêtre d'animation accessible via **Windows -> Animation -> Animation**
- Mettre l'animation créer précédemment dans votre animator

<img width="70%" src="https://s3.eu-west-1.amazonaws.com/builds.silkke.net/Github/SilkkeConnectUnity/avatar_v1_v2/animation_panel_unity.png">


#### Par script

- Il est possible d'accéder aux morph directement en appelant la fonction **GetComponent<SkinnedMeshRenderer>().SetBlendShapeWeight(int index, float value);** sur l'objet ayant le "SkinnedMeshRenderer". ("Body" dans notre cas)
   - index: l'index du morph
   - value: la valeur du morph [0:100]
