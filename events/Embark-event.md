Triggered when you transition from on foot to a ship or SRV.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `tomulticrew` True if embarking to another player's ship

  * `toship` True if embarking to your own ship

  * `tosrv` True if embarking to an SRV

  * `totransport` True if embarking to a transport ship (e.g. taxi or dropship)

  * `systemname` The name of the star system in which the commander is embarking

  * `bodyname` The name of the body from which the commander is embarking (if any)

  * `station` The name of the station from which the commander is embarking (if any)

  * `stationtype` The type of station from which the commander is embarking (if any)

  * `onstation` True if embarking from a station

  * `onplanet` True if embarking from a planet

To respond to this event in VoiceAttack, create a command entitled ((EDDI embark)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI embark bodyname}` The name of the body from which the commander is embarking (if any)
  * `{BOOL:EDDI embark onplanet}` True if embarking from a planet
  * `{BOOL:EDDI embark onstation}` True if embarking from a station
  * `{TXT:EDDI embark station}` The name of the station from which the commander is embarking (if any)
  * `{TXT:EDDI embark stationtype}` The type of station from which the commander is embarking (if any)
  * `{TXT:EDDI embark systemname}` The name of the star system in which the commander is embarking
  * `{BOOL:EDDI embark tomulticrew}` True if embarking to another player's ship
  * `{BOOL:EDDI embark toship}` True if embarking to your own ship
  * `{BOOL:EDDI embark tosrv}` True if embarking to an SRV
  * `{BOOL:EDDI embark totransport}` True if embarking to a transport ship (e.g. taxi or dropship)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

