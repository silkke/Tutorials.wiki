##   IK Rig and Retarget

IK Rigs are the primary Assets you will be using when using the IK Rig system. Every differents skeletal meshes need it proper IK Rig to retarget Skeletal. 

- Silkke Baseproject contain an IK Rig target from our basemesh named "IK_Silkke" (path : Content/Silkke_Character/IK_Retarget). Into the same folder you have other IK Rig source ready to use : 
 
       - ActorCore skeletal source named "IK_ActorCore"
       - Mixamo skeletal source named "IK_Mixamo"
       - MetaHuman Skeletal source named "IK_Metahuman"

note : If you have your proper Skeletal animation source (like Motion capture or other you need to make your IK Rig source cf : https://docs.unrealengine.com/5.0/en-US/ik-rig-in-unreal-engine/)

You also have into this folder an __IK Retargeter named "IK_Retargeter_Silkke" 



Additionally, the IK Retargeting system can be used to transfer animations between characters of varying proportions, between IK rigs system

- Silkke Baseproject contain an IK Retarget where you can set an IK Rig source (new IK rig created or one of existing list into base project) and an IK Rig target it sould be "IK_Silkke" to transfer animation into our Basemesh.

##   Runtime Retarget 