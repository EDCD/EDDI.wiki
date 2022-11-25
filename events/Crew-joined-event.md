Triggered when you join a crew.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.captain}*  - The name of the captain of the crew you have joined

  - *{event.telepresence}*  - True if you joined via telepresence


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew joined)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI crew joined captain}*  - The name of the captain of the crew you have joined

  - *{BOOL:EDDI crew joined telepresence}*  - True if you joined via telepresence


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

