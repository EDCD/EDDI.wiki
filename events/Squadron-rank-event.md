Triggered when your rank with a squadron has changed.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The squadron name

  * `oldrank` The old rank

  * `newrank` The new rank

To respond to this event in VoiceAttack, create a command entitled ((EDDI squadron rank)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI squadron rank name}` The squadron name
  * `{INT:EDDI squadron rank newrank}` The new rank
  * `{INT:EDDI squadron rank oldrank}` The old rank


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

