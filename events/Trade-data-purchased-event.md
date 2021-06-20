Triggered when you purchase trade data.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.price}*  - The price of the purchase

  - *{event.system}*  - The system for which trade data was purchased


To respond to this event in VoiceAttack, create a command entitled ((EDDI trade data purchased)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI trade data purchased price}*  - The price of the purchase

  - *{TXT:EDDI trade data purchased system}*  - The system for which trade data was purchased


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

