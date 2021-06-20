Triggered when you fail a mission.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.fine}*  - The fine levied

  - *{event.missionid}*  - The ID of the mission

  - *{event.name}*  - The name of the mission


To respond to this event in VoiceAttack, create a command entitled ((EDDI mission failed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI mission failed fine}*  - The fine levied

  - *{DEC:EDDI mission failed missionid}*  - The ID of the mission

  - *{TXT:EDDI mission failed name}*  - The name of the mission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

