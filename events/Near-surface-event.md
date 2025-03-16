Triggered when you enter or depart the gravity well around a surface.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.approaching_surface}*  - A boolean value. True if you are entering the gravity well and and false if you are leaving

  - *{event.bodyId}*  - The numeric ID of the body

  - *{event.bodyname}*  - The name of the body

  - *{event.shortname}*  - The short name of the body, less the system name

  - *{event.systemAddress}*  - The numeric system address of the star system

  - *{event.systemname}*  - The name of the starsystem


To respond to this event in VoiceAttack, create a command entitled ((EDDI near surface)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI near surface approaching surface}*  - A boolean value. True if you are entering the gravity well and and false if you are leaving

  - *{DEC:EDDI near surface body id}*  - The numeric ID of the body

  - *{TXT:EDDI near surface bodyname}*  - The name of the body

  - *{TXT:EDDI near surface shortname}*  - The short name of the body, less the system name

  - *{DEC:EDDI near surface system address}*  - The numeric system address of the star system

  - *{TXT:EDDI near surface systemname}*  - The name of the starsystem


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

