Triggered when you activate or deactivate silent running.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.silentrunning}*  - A boolean value. True if silent running is active.


To respond to this event in VoiceAttack, create a command entitled ((EDDI silent running)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI silent running silentrunning}*  - A boolean value. True if silent running is active.


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

