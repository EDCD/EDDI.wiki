Triggered when you repair your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `item` The item repaired, if repairing a specific item

  * `price` The price of the repair

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship repaired)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI ship repaired item}` The item repaired, if repairing a specific item
  * `{DEC:EDDI ship repaired price}` The price of the repair

