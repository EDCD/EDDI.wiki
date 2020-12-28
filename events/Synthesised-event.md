Triggered when you synthesise something from materials.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `synthesis` The thing that has been synthesised

  * `materials` Types and amounts of materials used in the synthesis

To respond to this event in VoiceAttack, create a command entitled ((EDDI synthesised)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI synthesised synthesis}` The thing that has been synthesised


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

