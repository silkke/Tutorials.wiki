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
### STEP 2 : Verify retargeting system 
### STEP 3 : Make your animation sequence 



Additionally, the IK Retargeting system can be used to transfer animations between characters of varying proportions, between IK rigs system

- Silkke Baseproject contain an IK Retarget where you can set an IK Rig source (new IK rig created or one of existing list into base project) and an IK Rig target it sould be "IK_Silkke" to transfer animation into our Basemesh.

##   Runtime Retarget 