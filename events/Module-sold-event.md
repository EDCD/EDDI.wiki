Triggered when you sell a module to outfitting.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `slot` The outfitting slot

  * `item` The item being sold

  * `price` The price of the item being sold

  * `ship` The ship from which the item was sold

  * `shipid` The ID of the ship from which the item was sold

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI module sold item}` The item being sold
  * `{DEC:EDDI module sold price}` The price of the item being sold
  * `{TXT:EDDI module sold ship}` The ship from which the item was sold
  * `{INT:EDDI module sold shipid}` The ID of the ship from which the item was sold
  * `{TXT:EDDI module sold slot}` The outfitting slot

