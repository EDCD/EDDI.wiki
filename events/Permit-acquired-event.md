Triggered when you acquire a permit from the mission board.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.faction}*  - The faction issuing the permit


To respond to this event in VoiceAttack, create a command entitled ((EDDI permit acquired)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI permit acquired faction}*  - The faction issuing the permit


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

