# Animation Blueprint

Into the Baseproject we have a character blueprint and two animations blueprint linked to silkke Basemesh and target digital human. 

* Character blueprint named "BP_Model" contain our Basemesh linked to our target character and all assets package. This character blueprint can be called into a level sequence for exemple (path : Content/Silkke_Character)
* animation blueprint named "AnimBP_BM_Classic" contain a "default slot" that operate our body animation system that can be removed or editing by another animation system (path : Content/Silkke_Character/Animation)
* animation blueprint named "AnimBP_Retarget" contain a "default slot" that operate our face animation system that can be removed or editing by another face animation system. It contains also a "Retarget Pose From Mesh" node that operate our runtime retargeting system that can't be removed if you want to use retargeting system (path : Content/Silkke_Character/Animation) 

runtime retarget : https://docs.unrealengine.com/5.1/en-US/runtime-ik-retargeting-in-unreal-engine/



