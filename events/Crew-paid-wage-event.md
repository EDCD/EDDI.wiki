Triggered when npc crew receives a profit share.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The amount paid to the crewmember

  - *{event.crewid}*  - The ID of the crewmember

  - *{event.name}*  - The name of the crewmember


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew paid wage)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI crew paid wage amount}*  - The amount paid to the crewmember

  - *{DEC:EDDI crew paid wage crewid}*  - The ID of the crewmember

  - *{TXT:EDDI crew paid wage name}*  - The name of the crewmember


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

