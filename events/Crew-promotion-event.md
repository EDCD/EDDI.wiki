Triggered when crewmember combat rank increases.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.combatrating}*  - The combat rating of the crewmember promoted

  - *{event.crewid}*  - The ID of the crewmember promoted

  - *{event.name}*  - The name of the crewmember promoted


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew promotion)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI crew promotion combatrating}*  - The combat rating of the crewmember promoted

  - *{DEC:EDDI crew promotion crewid}*  - The ID of the crewmember promoted

  - *{TXT:EDDI crew promotion name}*  - The name of the crewmember promoted


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

