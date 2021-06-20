Triggered when your role in the crew changes.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.role}*  - The crew role you have been assigned (gunner, fighter, idle)


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew role changed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI crew role changed role}*  - The crew role you have been assigned (gunner, fighter, idle)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

