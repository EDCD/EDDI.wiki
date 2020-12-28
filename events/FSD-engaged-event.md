Triggered when your FSD has engaged.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `target` The target frame (Supercruise/Hyperspace)

  * `system` The destination system (only if type is Hyperspace)

  * `stellarclass` The class of the destination primary star (only if type is Hyperspace)

To respond to this event in VoiceAttack, create a command entitled ((EDDI fsd engaged)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI fsd engaged stellarclass}` The class of the destination primary star (only if type is Hyperspace)
  * `{TXT:EDDI fsd engaged system}` The destination system (only if type is Hyperspace)
  * `{TXT:EDDI fsd engaged target}` The target frame (Supercruise/Hyperspace)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

