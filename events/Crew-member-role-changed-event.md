Triggered when a crew member changes their role.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `crew` The name of the crew member who changed their role

  * `role` The new role of the crew member

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew member role changed)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI crew member role changed crew}` The name of the crew member who changed their role
  * `{TXT:EDDI crew member role changed role}` The new role of the crew member


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

