Triggered when the cargo inventory is updated.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `cargocarried` The current tonnage cargo carried

To respond to this event in VoiceAttack, create a command entitled ((EDDI cargo updated)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI cargo updated cargocarried}` The current tonnage cargo carried

