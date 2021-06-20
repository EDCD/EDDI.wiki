Triggered when a mission has expired.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.missionid}*  - The ID of the mission

  - *{event.name}*  - The name of the mission


To respond to this event in VoiceAttack, create a command entitled ((EDDI mission expired)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI mission expired missionid}*  - The ID of the mission

  - *{TXT:EDDI mission expired name}*  - The name of the mission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

