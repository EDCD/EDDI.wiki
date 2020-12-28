Triggered when your ship requests docking at a station or outpost.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `station` The station at which the commander has requested docking

  * `stationtype` The localized model / type of the station at which the commander has requested docking

  * `stationDefinition` The model / type of the station at which the commander has requested docking (this is an object)

To respond to this event in VoiceAttack, create a command entitled ((EDDI docking requested)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI docking requested station}` The station at which the commander has requested docking
  * `{TXT:EDDI docking requested stationtype}` The localized model / type of the station at which the commander has requested docking


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

