Triggered when crewmember combat rank increases.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the crewmember promoted

  * `crewid` The ID of the crewmember promoted

  * `combatrating` The combat rating of the crewmember promoted

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew promotion)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI crew promotion combatrating}` The combat rating of the crewmember promoted
  * `{DEC:EDDI crew promotion crewid}` The ID of the crewmember promoted
  * `{TXT:EDDI crew promotion name}` The name of the crewmember promoted


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

