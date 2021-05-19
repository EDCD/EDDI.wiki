Triggered when booking a taxi or deployment for on foot combat.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `transporttype` The type of transport being booked (e.g. "Taxi", "Dropship")

  * `price` The credits that you paid for the transport)

  * `starsystem` The destination star system

  * `destination` The destination location name

To respond to this event in VoiceAttack, create a command entitled ((EDDI book transport)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI book transport destination}` The destination location name
  * `{INT:EDDI book transport price}` The credits that you paid for the transport)
  * `{TXT:EDDI book transport starsystem}` The destination star system
  * `{TXT:EDDI book transport transporttype}` The type of transport being booked (e.g. "Taxi", "Dropship")


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

