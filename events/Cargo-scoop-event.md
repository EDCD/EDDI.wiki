Triggered when you deploy or retract your cargo scoop.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `deployed` A boolean value. True if your cargo scoop is deployed.

To respond to this event in VoiceAttack, create a command entitled ((EDDI cargo scoop)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI cargo scoop deployed}` A boolean value. True if your cargo scoop is deployed.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

