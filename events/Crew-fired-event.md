Triggered when you fire crew.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.crewid}*  - The ID of the crewmember being assigned

  - *{event.name}*  - The name of the crewmember being fired


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew fired)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI crew fired crewid}*  - The ID of the crewmember being assigned

  - *{TXT:EDDI crew fired name}*  - The name of the crewmember being fired


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

