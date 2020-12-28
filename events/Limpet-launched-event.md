Triggered launch a limpet from your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `kind` The kind of limpet launched

To respond to this event in VoiceAttack, create a command entitled ((EDDI limpet launched)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI limpet launched kind}` The kind of limpet launched


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

