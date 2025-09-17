Triggered when your status with a squadron has changed.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - The squadron name

  - *{event.squadronID}*  - The squadron's numeric ID

  - *{event.status}*  - The squadron status (`applied`, `created`, `disbanded`, `invited`, `joined`, `kicked`, `left`)


To respond to this event in VoiceAttack, create a command entitled ((EDDI squadron status)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI squadron status}*  - The squadron status (`applied`, `created`, `disbanded`, `invited`, `joined`, `kicked`, `left`)

  - *{TXT:EDDI squadron status name}*  - The squadron name

  - *{INT:EDDI squadron status squadron id}*  - The squadron's numeric ID


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

