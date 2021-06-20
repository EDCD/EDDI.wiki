Triggered when you buy limpets from a station.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The amount of limpets purchased

  - *{event.price}*  - The price paid per limpet


To respond to this event in VoiceAttack, create a command entitled ((EDDI limpet purchased)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI limpet purchased amount}*  - The amount of limpets purchased

  - *{INT:EDDI limpet purchased price}*  - The price paid per limpet


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

