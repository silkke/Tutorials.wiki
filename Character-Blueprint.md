# Animation Blueprint

Into Baseproject we have a character blueprint and two animations blueprint linked to silkke Basemesh and target digital human. 

* Character blueprint named "BP_Model" can be called into a level sequence for exemple (path : Content/Silkke_Character)
* animation blueprint named "AnimBP_BM_Classic" contain a "default slot" that operate our body animation system (path : Content/Silkke_Character/Animation)
* animation blueprint named "AnimBP_Retarget" contain a "default slot" that operate our face animation system plus a "Retarget Pose From Mesh" node that operate our runtime retargeting system (path : Content/Silkke_Character/Animation)



