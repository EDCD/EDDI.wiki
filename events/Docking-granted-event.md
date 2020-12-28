Triggered when your ship is granted docking permission at a station or outpost.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `station` The station at which the commander has been granted docking

  * `stationtype` The localized model / type of the station at which the commander has been granted docking

  * `stationDefinition` The model / type of the station at which the commander has been granted docking (this is an object)

  * `landingpad` The landing pad at which the commander has been granted docking

To respond to this event in VoiceAttack, create a command entitled ((EDDI docking granted)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI docking granted landingpad}` The landing pad at which the commander has been granted docking
  * `{TXT:EDDI docking granted station}` The station at which the commander has been granted docking
  * `{TXT:EDDI docking granted stationtype}` The localized model / type of the station at which the commander has been granted docking


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

