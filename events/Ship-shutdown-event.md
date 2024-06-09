Triggered when your ship's system is forced to shutdown.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.partialshutdown}*  - True if shutdown is momentary, with flickering power which does not fully disable the ship


To respond to this event in VoiceAttack, create a command entitled ((EDDI ship shutdown)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI ship shutdown partialshutdown}*  - True if shutdown is momentary, with flickering power which does not fully disable the ship


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

