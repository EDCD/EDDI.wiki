Triggered when you obtain an inventory of your cargo.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `inventory` The cargo in your inventory

  * `cargocarried` The total amount of cargo in your inventory

To respond to this event in VoiceAttack, create a command entitled ((EDDI cargo inventory)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI cargo inventory cargocarried}` The total amount of cargo in your inventory

