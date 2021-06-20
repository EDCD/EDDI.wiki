Triggered when you approach a settlement.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyname}*  - The name of the body containing the settlement

  - *{event.latitude}*  - The latitude coordinate of the settlement (if given)

  - *{event.longitude}*  - The longitude coordinate of the settlement (if given)

  - *{event.name}*  - The name of the settlement


To respond to this event in VoiceAttack, create a command entitled ((EDDI settlement approached)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI settlement approached bodyname}*  - The name of the body containing the settlement

  - *{DEC:EDDI settlement approached latitude}*  - The latitude coordinate of the settlement (if given)

  - *{DEC:EDDI settlement approached longitude}*  - The longitude coordinate of the settlement (if given)

  - *{TXT:EDDI settlement approached name}*  - The name of the settlement


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

