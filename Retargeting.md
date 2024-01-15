##   IK Rig and Retarget

IK Rigs are setup in relation to each différents skeletal mesh source. Every differents skeletal meshes need IK Rig to retarget animation from a skeletal to another. 

Silkke Baseproject contain an IK Rig target from our Basemesh (path : Content/Silkke_Character/IK_Retarget). 

     * Silkke skeletal target named "IK_Silkke"

Into the same folder you have mutiple IK Rig source ready to use : 

     * ActorCore skeletal source named "IK_ActorCore"
     * Mixamo skeletal source named "IK_Mixamo"
     * MetaHuman Skeletal source named "IK_Metahuman"

_> note : If you have your proper Skeletal animation source (like Motion capture or other you need to make your proper IK Rig source cf : https://docs.unrealengine.com/5.0/en-US/ik-rig-in-unreal-engine/)_

**STEP 1 ** : You also have into this folder an IK Retargeter named "IK_Retargeter_Silkke" 



Additionally, the IK Retargeting system can be used to transfer animations between characters of varying proportions, between IK rigs system

- Silkke Baseproject contain an IK Retarget where you can set an IK Rig source (new IK rig created or one of existing list into base project) and an IK Rig target it sould be "IK_Silkke" to transfer animation into our Basemesh.

##   Runtime Retarget 