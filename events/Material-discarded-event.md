Triggered when you discard a material.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the discarded material

  * `amount` The amount of the discarded material

To respond to this event in VoiceAttack, create a command entitled ((EDDI material discarded)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI material discarded amount}` The amount of the discarded material
  * `{TXT:EDDI material discarded name}` The name of the discarded material


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

