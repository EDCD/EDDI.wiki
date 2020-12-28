Triggered when a crew member launches the fighter.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `crew` The name of the crew member who launched

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew member launched)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI crew member launched crew}` The name of the crew member who launched


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

