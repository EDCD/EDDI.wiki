Triggered when your SRV enters or leaves the restriction zone around a ship..
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `deployable` A boolean value. True if you are leaving the restriction zone around a ship.

To respond to this event in VoiceAttack, create a command entitled ((EDDI srv turret deployable)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI srv turret deployable deployable}` A boolean value. True if you are leaving the restriction zone around a ship.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

