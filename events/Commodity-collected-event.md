Triggered when you pick up a commodity in your ship or SRV.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodity` The name of the commodity collected

  * `stolen` If the cargo is stolen

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI commodity collected commodity}` The name of the commodity collected
  * `{BOOL:EDDI commodity collected stolen}` If the cargo is stolen

