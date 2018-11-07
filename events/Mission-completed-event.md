Triggered when you complete a mission.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `missionid` The ID of the mission

  * `name` The name of the mission

  * `faction` The faction receiving the mission

  * `communal` True if the mission is a community goal

  * `commodity` The commodity involved in the mission (if applicable)

  * `amount` The amount of the commodity involved in the mission (if applicable)

  * `reward` The monetary reward for completing the mission

  * `commodityrewards` The commodity rewards for completing the mission

  * `donation` The monetary donation when completing the mission

When using this event in VoiceAttack the information about this event is available as follows


  * `{INT:EDDI mission completed amount}` The amount of the commodity involved in the mission (if applicable)
  * `{TXT:EDDI mission completed commodity}` The commodity involved in the mission (if applicable)
  * `{BOOL:EDDI mission completed communal}` True if the mission is a community goal
  * `{DEC:EDDI mission completed donation}` The monetary donation when completing the mission
  * `{TXT:EDDI mission completed faction}` The faction receiving the mission
  * `{DEC:EDDI mission completed missionid}` The ID of the mission
  * `{TXT:EDDI mission completed name}` The name of the mission
  * `{DEC:EDDI mission completed reward}` The monetary reward for completing the mission

