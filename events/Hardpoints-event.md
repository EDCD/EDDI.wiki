Triggered when you deploy or retract your hardpoints.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.deployed}*  - A boolean value. True if you hardpoints are deployed.


To respond to this event in VoiceAttack, create a command entitled ((EDDI hardpoints)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI hardpoints deployed}*  - A boolean value. True if you hardpoints are deployed.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

