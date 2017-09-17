Triggered when you store a module.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `slot` The outfitting slot

  * `ship` The ship from which the module was stored

  * `shipid` The ID of the ship from which the module was stored

  * `item` The item being stored

  * `modifications` The name of Engineer modifications (if any)

  * `replacementitem` The item being replaced (if a core module)

  * `cost` The cost of storage (if any)

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI module stored cost}` The cost of storage (if any)
  * `{TXT:EDDI module stored item}` The item being stored
  * `{TXT:EDDI module stored modifications}` The name of Engineer modifications (if any)
  * `{TXT:EDDI module stored ship}` The ship from which the module was stored
  * `{INT:EDDI module stored shipid}` The ID of the ship from which the module was stored
  * `{TXT:EDDI module stored slot}` The outfitting slot

