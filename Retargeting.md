##   IK Rig and Retarget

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
### STEP 1 : Import an animation 

For this exemple we will import animation from Actorcore librairy : 

1. Download fbx animation in 30 or 60 fps from marketplace 
2. Import your fbx animation into UE5 and select the the right skeleton (here we are "Motion-dummy_male.skeleton1" : Actorcore skeletal)
> <img width="407" alt="Capture d'écran 2024-01-15 154030" src="https://github.com/silkke/Tutorials/assets/35964662/39906068-76f4-4641-9c10-4e6b77521b8d">

***
### STEP 2 : Verify retargeting system 

1. Open "IK_retargeter_Silkke" previously annonced and follow this 3 steps : 

     * (1) Into the detail panel select the IK Rig source you need here is "IK_ActorCore" the Target source already need to be "IK_Silkke" 
     * (2) Change current retarget pose corresponding to the IK here is "Pose_ActorCore"
     * (3) Into chain mapping panel click on Auto-map chain and select "Map All(Exact)"
> ![Capture d'écran 2024-01-15 154030](https://github.com/silkke/Tutorials/assets/35964662/98e89141-20cf-4207-a805-6da0fc52eb9f)



### STEP 3 : Make your animation sequence 

