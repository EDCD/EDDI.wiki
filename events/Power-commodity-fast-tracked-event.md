Triggered when a commander fast tracks a commodity of a power.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The number of credits spent fast tracking

  - *{event.power}*  - The name of the power for which the commander is fast tracking the commodity


To respond to this event in VoiceAttack, create a command entitled ((EDDI power commodity fast tracked)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI power commodity fast tracked amount}*  - The number of credits spent fast tracking

  - *{TXT:EDDI power commodity fast tracked power}*  - The name of the power for which the commander is fast tracking the commodity


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

