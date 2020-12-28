Triggered when you abandon a mission.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `missionid` The ID of the mission

  * `name` The name of the mission

  * `fine` The fine levied

To respond to this event in VoiceAttack, create a command entitled ((EDDI mission abandoned)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI mission abandoned fine}` The fine levied
  * `{DEC:EDDI mission abandoned missionid}` The ID of the mission
  * `{TXT:EDDI mission abandoned name}` The name of the mission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

