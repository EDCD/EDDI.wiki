Triggered when a commander claims salary from a power.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The salary claimed

  - *{event.power}*  - The name of the power for which the commander is claiming salary


To respond to this event in VoiceAttack, create a command entitled ((EDDI power salary claimed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI power salary claimed amount}*  - The salary claimed

  - *{TXT:EDDI power salary claimed power}*  - The name of the power for which the commander is claiming salary


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

