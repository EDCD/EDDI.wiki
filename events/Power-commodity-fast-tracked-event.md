Triggered when a commander fast tracks a commodity of a power.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `power` The name of the power for which the commander is fast tracking the commodity

  * `amount` The number of credits spent fast tracking

When using this event in VoiceAttack the information about this event is available as follows


  * `{INT:EDDI power commodity fast tracked amount}` The number of credits spent fast tracking
  * `{TXT:EDDI power commodity fast tracked power}` The name of the power for which the commander is fast tracking the commodity

