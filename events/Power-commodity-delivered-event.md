Triggered when a commander delivers a commodity to a power.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The amount of the commodity the commander is delivering

  - *{event.commodity}*  - The name of the commodity the commander is delivering

  - *{event.power}*  - The name of the power for which the commander is delivering the commodity


To respond to this event in VoiceAttack, create a command entitled ((EDDI power commodity delivered)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI power commodity delivered amount}*  - The amount of the commodity the commander is delivering

  - *{TXT:EDDI power commodity delivered commodity}*  - The name of the commodity the commander is delivering

  - *{TXT:EDDI power commodity delivered power}*  - The name of the power for which the commander is delivering the commodity


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

