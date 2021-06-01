Triggered when you complete a mission.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `missionid` The ID of the mission

  * `name` The name of the mission

  * `faction` The faction receiving the mission

  * `communal` True if the mission is a community goal

  * `commodity` The commodity involved in the mission (if applicable)

  * `microresource` The micro-resource (on foot item) involved in the mission (if applicable)

  * `amount` The amount of the commodity involved in the mission (if applicable)

  * `reward` The monetary reward for completing the mission

  * `permitsawarded` The permits rewarded for completing the mission

  * `commodityrewards` The commodity rewarded for completing the mission

  * `materialsrewards` The materials rewarded for completing the mission

  * `microresourcerewards` The micro-resource (on foot items) rewarded for completing the mission

  * `donation` The monetary donation when completing the mission

  * `rewardPermit` The permit reward name (if applicable)

  * `rewardCommodity` The commodity reward name (if applicable)

  * `rewardCommodityAmount` The amount of the commodity reward (if applicable)

  * `rewardMaterial` The material reward name (if applicable)

  * `rewardMaterialAmount` The amount of the material reward (if applicable)

  * `rewardMicroResource` The micro-resource (on foot item) reward name (if applicable)

  * `rewardMicroResourceAmount` The amount of the micro-resource (on foot item) reward (if applicable)

To respond to this event in VoiceAttack, create a command entitled ((EDDI mission completed)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI mission completed amount}` The amount of the commodity involved in the mission (if applicable)
  * `{TXT:EDDI mission completed commodity}` The commodity involved in the mission (if applicable)
  * `{BOOL:EDDI mission completed communal}` True if the mission is a community goal
  * `{DEC:EDDI mission completed donation}` The monetary donation when completing the mission
  * `{TXT:EDDI mission completed faction}` The faction receiving the mission
  * `{TXT:EDDI mission completed microresource}` The micro-resource (on foot item) involved in the mission (if applicable)
  * `{DEC:EDDI mission completed missionid}` The ID of the mission
  * `{TXT:EDDI mission completed name}` The name of the mission
  * `{DEC:EDDI mission completed reward}` The monetary reward for completing the mission
  * `{TXT:EDDI mission completed rewardCommodity}` The commodity reward name (if applicable)
  * `{INT:EDDI mission completed rewardCommodityAmount}` The amount of the commodity reward (if applicable)
  * `{TXT:EDDI mission completed rewardMaterial}` The material reward name (if applicable)
  * `{INT:EDDI mission completed rewardMaterialAmount}` The amount of the material reward (if applicable)
  * `{TXT:EDDI mission completed rewardMicroResource}` The micro-resource (on foot item) reward name (if applicable)
  * `{INT:EDDI mission completed rewardMicroResourceAmount}` The amount of the micro-resource (on foot item) reward (if applicable)
  * `{TXT:EDDI mission completed rewardPermit}` The permit reward name (if applicable)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

