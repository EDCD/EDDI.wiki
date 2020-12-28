Triggered at startup to provide basic squadron information.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The squadron name

  * `rank` The current rank

To respond to this event in VoiceAttack, create a command entitled ((EDDI squadron startup)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI squadron startup name}` The squadron name
  * `{INT:EDDI squadron startup rank}` The current rank


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

