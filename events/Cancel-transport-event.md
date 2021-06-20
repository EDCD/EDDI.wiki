Triggered when canceling a taxi or deployment for on foot combat.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.refund}*  - The credits that you were refunded for the cancelled transport)

  - *{event.transporttype}*  - The type of transport being cancelled (e.g. "Taxi", "Dropship")


To respond to this event in VoiceAttack, create a command entitled ((EDDI cancel transport)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI cancel transport refund}*  - The credits that you were refunded for the cancelled transport)

  - *{TXT:EDDI cancel transport transporttype}*  - The type of transport being cancelled (e.g. "Taxi", "Dropship")


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

