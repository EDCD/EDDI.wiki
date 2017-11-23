Triggered when you complete a ship transfer.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `shipid` The ID of the ship that was transferred

  * `ship` The ship that was transferred

  * `station` The station from which the ship was transferred

  * `system` The system from which the ship was transferred

  * `distance` The distance that the transferred ship travelled, in light years

  * `price` The price of transferring the ship

  * `time` The time elapsed during the transfer (in seconds)

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI ship arrived distance}` The distance that the transferred ship travelled, in light years
  * `{DEC:EDDI ship arrived price}` The price of transferring the ship
  * `{TXT:EDDI ship arrived ship}` The ship that was transferred
  * `{INT:EDDI ship arrived shipid}` The ID of the ship that was transferred
  * `{TXT:EDDI ship arrived station}` The station from which the ship was transferred
  * `{TXT:EDDI ship arrived system}` The system from which the ship was transferred
  * `{DEC:EDDI ship arrived time}` The time elapsed during the transfer (in seconds)

