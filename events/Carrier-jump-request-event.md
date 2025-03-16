Triggered when you request that your fleet carrier performs a jump.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyId}*  - The numeric ID of the destination body, if any

  - *{event.bodyname}*  - The name of the destination body, if any

  - *{event.shortname}*  - The short name of the destination body, if any

  - *{event.systemAddress}*  - The numeric system address of the destination star system

  - *{event.systemname}*  - The name of the destination star system


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier jump request)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI carrier jump request body id}*  - The numeric ID of the destination body, if any

  - *{TXT:EDDI carrier jump request bodyname}*  - The name of the destination body, if any

  - *{TXT:EDDI carrier jump request shortname}*  - The short name of the destination body, if any

  - *{DEC:EDDI carrier jump request system address}*  - The numeric system address of the destination star system

  - *{TXT:EDDI carrier jump request systemname}*  - The name of the destination star system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

