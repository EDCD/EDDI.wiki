Triggered when you assign crew.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the crewmember being assigned

  * `crewid` The ID of the crewmember being assigned

  * `role` The role to which the crewmember is being assigned

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew assigned)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI crew assigned crewid}` The ID of the crewmember being assigned
  * `{TXT:EDDI crew assigned name}` The name of the crewmember being assigned
  * `{TXT:EDDI crew assigned role}` The role to which the crewmember is being assigned


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

