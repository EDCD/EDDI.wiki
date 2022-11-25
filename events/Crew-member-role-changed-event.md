Triggered when a crew member changes their role.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.crew}*  - The name of the crew member who changed their role

  - *{event.role}*  - The new role of the crew member

  - *{event.telepresence}*  - True if the crew member joined via telepresence


To respond to this event in VoiceAttack, create a command entitled ((EDDI crew member role changed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI crew member role changed crew}*  - The name of the crew member who changed their role

  - *{TXT:EDDI crew member role changed role}*  - The new role of the crew member

  - *{BOOL:EDDI crew member role changed telepresence}*  - True if the crew member joined via telepresence


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

