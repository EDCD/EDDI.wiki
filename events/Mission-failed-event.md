Triggered when you fail a mission.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `missionid` The ID of the mission

  * `name` The name of the mission

  * `fine` The fine levied

To respond to this event in VoiceAttack, create a command entitled ((EDDI mission failed)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI mission failed fine}` The fine levied
  * `{DEC:EDDI mission failed missionid}` The ID of the mission
  * `{TXT:EDDI mission failed name}` The name of the mission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

