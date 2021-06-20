Triggered at startup to provide basic squadron information.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - The squadron name

  - *{event.rank}*  - The current rank


To respond to this event in VoiceAttack, create a command entitled ((EDDI squadron startup)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI squadron startup name}*  - The squadron name

  - *{INT:EDDI squadron startup rank}*  - The current rank


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

