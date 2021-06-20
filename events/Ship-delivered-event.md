Triggered when your newly-purchased ship is delivered to you.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.ship}*  - The ship that was delivered

  - *{event.shipid}*  - The ID of the ship that was delivered


To respond to this event in VoiceAttack, create a command entitled ((EDDI ship delivered)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI ship delivered ship}*  - The ship that was delivered

  - *{INT:EDDI ship delivered shipid}*  - The ID of the ship that was delivered


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

