Triggered when you clear your save.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - The name of the player whose save has been cleared


To respond to this event in VoiceAttack, create a command entitled ((EDDI cleared save)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI cleared save name}*  - The name of the player whose save has been cleared


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

