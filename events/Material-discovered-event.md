Triggered when you discover a material.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - The name of the discovered material


To respond to this event in VoiceAttack, create a command entitled ((EDDI material discovered)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI material discovered name}*  - The name of the discovered material


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

