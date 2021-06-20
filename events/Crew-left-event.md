Triggered when you leave a crew.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.captain}*  - The name of the captain of the crew you have left


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew left)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI crew left captain}*  - The name of the captain of the crew you have left


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

