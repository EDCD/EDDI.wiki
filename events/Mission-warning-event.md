Triggered when a mission is about to expire, based on a set threshold.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `missionid` The ID of the mission

  * `name` The name of the mission

  * `remaining` The time remaining (in minutes) to complete the mission

To respond to this event in VoiceAttack, create a command entitled ((EDDI mission warning)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI mission warning missionid}` The ID of the mission
  * `{TXT:EDDI mission warning name}` The name of the mission
  * `{INT:EDDI mission warning remaining}` The time remaining (in minutes) to complete the mission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

