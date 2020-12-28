Triggered when you eject a commodity from your ship or SRV.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodity` The name of the commodity ejected

  * `amount` The amount of cargo ejected

  * `abandoned` If the cargo has been abandoned

  * `missionid` ID of the mission-related commodity, if applicable

To respond to this event in VoiceAttack, create a command entitled ((EDDI commodity ejected)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI commodity ejected abandoned}` If the cargo has been abandoned
  * `{INT:EDDI commodity ejected amount}` The amount of cargo ejected
  * `{TXT:EDDI commodity ejected commodity}` The name of the commodity ejected
  * `{DEC:EDDI commodity ejected missionid}` ID of the mission-related commodity, if applicable


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

