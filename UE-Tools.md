# Animation Blueprint

Into the Baseproject we have a character blueprint and two animations blueprint linked to silkke Basemesh and target digital human. 

* Character blueprint named "BP_Model" contain our Basemesh linked to our target character and all assets package. This character blueprint can be called into a level sequence for exemple (path : Content/Silkke_Character)
* animation blueprint named "AnimBP_BM_Classic" contain a "default slot" that operate our body animation system that can be removed or editing by another animation system (path : Content/Silkke_Character/Animation)
* animation blueprint named "AnimBP_Retarget" contain a "default slot" that operate our face animation system that can be removed or editing by another face animation system. It contains also a "Retarget Pose From Mesh" node that operate our runtime retargeting system that can't be removed if you want to use retargeting system (path : Content/Silkke_Character/Animation) 

##  IK Rig and Retarget

IK Rigs are setup in relation to each différents skeletal mesh source. Every differents skeletal meshes need IK Rig to retarget animation from a skeletal to another. 

Silkke Baseproject contain an IK Rig target from our Basemesh (path : Content/Silkke_Character/IK_Retarget). 

     * Silkke IK rig target named "IK_Silkke"

Into the same folder you have mutiple IK Rig source ready to use : 

     * ActorCore IK rig source named "IK_ActorCore"
     * Mixamo IK rig source named "IK_Mixamo"
     * MetaHuman IK rig source named "IK_Metahuman"

Additionaly you have into this folder an IK Retargeter used to transfer animations between characters of varying proportions, make the bridge between differents IK rigs

     * Silkke IK retargeter named "IK_retargeter_Silkke"

_> note : If you have your proper Skeletal animation source (like Motion capture or other you need to make your proper IK Rig source cf : https://docs.unrealengine.com/5.0/en-US/ik-rig-in-unreal-engine/)

***
### STEP 1 : Import your animation 

For this exemple we will import animation from Actorcore librairy : 

1. Download fbx animation in 30 or 60 fps from marketplace 
2. Import your fbx animation into UE5 and select the the right skeleton (here we are "Motion-dummy_male.skeleton1" : Actorcore skeletal)
> <img width="407" alt="Capture d'écran 2024-01-15 154030" src="https://github.com/silkke/Tutorials/assets/35964662/39906068-76f4-4641-9c10-4e6b77521b8d">

***
### STEP 2 : Set and verify your retargeting system 

Open "IK_Retargeter_Silkke" previously annonced and follow this steps : 

1. Into the detail panel select the IK Rig source you need here is "IK_ActorCore" the Target source already need to be "IK_Silkke" 
1. Change current retarget pose corresponding to the IK here is "Pose_ActorCore"
1. Into chain mapping panel click on Auto-map chain and select "Map All(Exact)" and save you can previsualize all your imported 
1. Into asset browser panel you can test all your imported animation into our basemesh and check if animations are safe or any problems
> ![Capture d'écran 2024-01-15 154030](https://github.com/silkke/Tutorials/assets/35964662/e41a6acd-b02d-4b3b-b659-4901d87bcba0)

If you want to fix with detail the foot ik planting : https://docs.unrealengine.com/5.1/en-US/fix-foot-sliding-with-ik-retargeter-in-unreal-engine/





