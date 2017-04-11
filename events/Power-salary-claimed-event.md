Triggered when a commander claims salary from a power.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `power` The name of the power for which the commander is claiming salary

  * `amount` The salary claimed

When using this event in VoiceAttack the information about this event is available as follows


  * `{INT:EDDI power salary claimed amount}` The salary claimed
  * `{TXT:EDDI power salary claimed power}` The name of the power for which the commander is claiming salary

