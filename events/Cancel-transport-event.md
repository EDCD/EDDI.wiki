Triggered when canceling a taxi or deployment for on foot combat.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `transporttype` The type of transport being cancelled (e.g. "Taxi", "Dropship")

  * `refund` The credits that you were refunded for the cancelled transport)

To respond to this event in VoiceAttack, create a command entitled ((EDDI cancel transport)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI cancel transport refund}` The credits that you were refunded for the cancelled transport)
  * `{TXT:EDDI cancel transport transporttype}` The type of transport being cancelled (e.g. "Taxi", "Dropship")


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

