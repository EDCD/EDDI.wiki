Triggered when your SRV enters or leaves the restriction zone around a ship..

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.deployable}*  - A boolean value. True if you are leaving the restriction zone around a ship.


To respond to this event in VoiceAttack, create a command entitled ((EDDI srv turret deployable)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI srv turret deployable}*  - A boolean value. True if you are leaving the restriction zone around a ship.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

