Triggered when you deploy or retract your SRV's turret.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.deployed}*  - A boolean value. True if the turret is being deployed and false if it is being retracted


To respond to this event in VoiceAttack, create a command entitled ((EDDI srv turret)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI srv turret deployed}*  - A boolean value. True if the turret is being deployed and false if it is being retracted


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

