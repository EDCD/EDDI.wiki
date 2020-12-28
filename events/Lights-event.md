Triggered when you activate or deactivate your lights.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `lightson` A boolean value. True if your lights are on.

To respond to this event in VoiceAttack, create a command entitled ((EDDI lights)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI lights lightson}` A boolean value. True if your lights are on.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

