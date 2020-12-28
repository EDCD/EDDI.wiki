Triggered when you start a new game.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the new commander

  * `package` The starting package of the new commander

To respond to this event in VoiceAttack, create a command entitled ((EDDI commander started)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI commander started name}` The name of the new commander
  * `{TXT:EDDI commander started package}` The starting package of the new commander


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

