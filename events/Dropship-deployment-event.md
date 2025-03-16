Triggered when exiting a military dropship at an on-foot conflict zone.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyId}*  - The numeric ID of the body where the commander is deployed

  - *{event.bodyname}*  - The name of the body where the commander is deployed

  - *{event.systemAddress}*  - The numeric system address of the star system where the commander is deployed

  - *{event.systemname}*  - The name of the star system where the commander is deployed


To respond to this event in VoiceAttack, create a command entitled ((EDDI dropship deployment)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI dropship deployment body id}*  - The numeric ID of the body where the commander is deployed

  - *{TXT:EDDI dropship deployment bodyname}*  - The name of the body where the commander is deployed

  - *{DEC:EDDI dropship deployment system address}*  - The numeric system address of the star system where the commander is deployed

  - *{TXT:EDDI dropship deployment systemname}*  - The name of the star system where the commander is deployed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

