Triggered when you activate or deactivate your fuel scoop.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.active}*  - A boolean value. True if your fuel scoop is activated.


To respond to this event in VoiceAttack, create a command entitled ((EDDI fuel scoop)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI fuel scoop active}*  - A boolean value. True if your fuel scoop is activated.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

