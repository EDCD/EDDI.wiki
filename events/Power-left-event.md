Triggered when you leave a power.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.power}*  - The name of the power that the commander has left


To respond to this event in VoiceAttack, create a command entitled ((EDDI power left)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI power left power}*  - The name of the power that the commander has left


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

