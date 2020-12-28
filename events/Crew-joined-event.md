Triggered when you join a crew.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `captain` The name of the captain of the crew you have joined

To respond to this event in VoiceAttack, create a command entitled ((EDDI crew joined)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI crew joined captain}` The name of the captain of the crew you have joined


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

