Triggered when you pick up a commodity in your ship or SRV.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodity` The name of the commodity collected

  * `stolen` If the cargo is stolen

  * `missionid` ID of the mission-related commodity, if applicable

To respond to this event in VoiceAttack, create a command entitled ((EDDI commodity collected)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI commodity collected commodity}` The name of the commodity collected
  * `{DEC:EDDI commodity collected missionid}` ID of the mission-related commodity, if applicable
  * `{BOOL:EDDI commodity collected stolen}` If the cargo is stolen


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

