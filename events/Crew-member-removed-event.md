Triggered when you remove a commander from your crew.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `crew` The name of the crew member who was removed

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew member removed)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI crew member removed crew}` The name of the crew member who was removed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

