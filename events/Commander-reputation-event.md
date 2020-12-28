Triggered when your reputation is reported.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `empire` The percentage progress of the commander's empire superpower reputation

  * `federation` The percentage progress of the commander's federation superpower reputation

  * `independent` The percentage progress of the commander's independent faction reputation

  * `alliance` The percentage progress of the commander's alliance superpower reputation

To respond to this event in VoiceAttack, create a command entitled ((EDDI commander reputation)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI commander reputation alliance}` The percentage progress of the commander's alliance superpower reputation
  * `{DEC:EDDI commander reputation empire}` The percentage progress of the commander's empire superpower reputation
  * `{DEC:EDDI commander reputation federation}` The percentage progress of the commander's federation superpower reputation
  * `{DEC:EDDI commander reputation independent}` The percentage progress of the commander's independent faction reputation


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

