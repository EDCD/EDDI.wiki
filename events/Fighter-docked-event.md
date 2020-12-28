Triggered when you dock a fighter with your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `id` The fighter's id

To respond to this event in VoiceAttack, create a command entitled ((EDDI fighter docked)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI fighter docked id}` The fighter's id


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

