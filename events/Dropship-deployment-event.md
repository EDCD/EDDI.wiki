Triggered when exiting a military dropship at an on-foot conflict zone.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyname}*  - The name of the body where the commander is deployed

  - *{event.systemname}*  - The name of the star system where the commander is deployed


To respond to this event in VoiceAttack, create a command entitled ((EDDI dropship deployment)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI dropship deployment bodyname}*  - The name of the body where the commander is deployed

  - *{TXT:EDDI dropship deployment systemname}*  - The name of the star system where the commander is deployed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

