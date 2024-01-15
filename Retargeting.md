##   IK Rig

IK Rigs are the primary Assets you will be using when using the IK Rig system. Every differents skeletal meshes need it proper IK Rig to retarget Skeletal. 

- Silkke Baseproject contain an IK rig from multiple source
 
       - silkke skeletal named "IK_Silkke"
       - ActorCore skeletal source named "IK_ActorCore"
       - Mixamo skeletal source named "IK_Mixamo"
       - MetaHuman Skeletal source named "IK_Metahuman"
       - Daz skeletal source named "IK_Daz"

- If you have your proper Skeletal animation source (like Motion capture source or either) you need to make your IK Rig to retarget your animation source on our "IK_Silkke" Rig

##   IK Retargeter

Additionally, the IK Retargeting system can be used to transfer animations between characters of varying proportions, between IK rigs system

- Silkke Baseproject contain an IK Retarget where you can set an IK Rig source (new IK rig created or one of existing list into base project) and an IK Rig target it sould be "IK_Silkke" to transfer animation into our Basemesh.

##   Runtime Retarget 