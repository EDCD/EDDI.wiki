Triggered when you purchase a ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The ship that was purchased

  * `price` The price of the ship that was purchased

  * `soldship` The ship that was sold as part of the purchase

  * `soldshipid` The ID of the ship that was sold as part of the purchase

  * `soldprice` The credits obtained by selling the ship

  * `storedship` The ship that was stored as part of the purchase

  * `storedshipid` The ID of the ship that was stored as part of the purchase

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship purchased)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI ship purchased price}` The price of the ship that was purchased
  * `{TXT:EDDI ship purchased ship}` The ship that was purchased
  * `{DEC:EDDI ship purchased soldprice}` The credits obtained by selling the ship
  * `{TXT:EDDI ship purchased soldship}` The ship that was sold as part of the purchase
  * `{INT:EDDI ship purchased soldshipid}` The ID of the ship that was sold as part of the purchase
  * `{TXT:EDDI ship purchased storedship}` The ship that was stored as part of the purchase
  * `{INT:EDDI ship purchased storedshipid}` The ID of the ship that was stored as part of the purchase


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

