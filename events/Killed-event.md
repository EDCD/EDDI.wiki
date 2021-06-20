Triggered when you kill another player.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.rating}*  - The combat rating of the player killed

  - *{event.victim}*  - The name of the player killed


To respond to this event in VoiceAttack, create a command entitled ((EDDI killed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI killed rating}*  - The combat rating of the player killed

  - *{TXT:EDDI killed victim}*  - The name of the player killed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

