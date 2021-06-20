Triggered when your rank with a squadron has changed.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - The squadron name

  - *{event.newrank}*  - The new rank

  - *{event.oldrank}*  - The old rank


To respond to this event in VoiceAttack, create a command entitled ((EDDI squadron rank)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI squadron rank name}*  - The squadron name

  - *{INT:EDDI squadron rank newrank}*  - The new rank

  - *{INT:EDDI squadron rank oldrank}*  - The old rank


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

