Triggered when a commander votes for system perparation.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `power` The name of the power for which the commander is voting

  * `system` The name of the system for which the commander voted (might be missing due to journal bug)

  * `amount` The number of votes cast for the system

When using this event in VoiceAttack the information about this event is available as follows


  * `{INT:EDDI power preparation vote cast amount}` The number of votes cast for the system
  * `{TXT:EDDI power preparation vote cast power}` The name of the power for which the commander is voting
  * `{TXT:EDDI power preparation vote cast system}` The name of the system for which the commander voted (might be missing due to journal bug)

