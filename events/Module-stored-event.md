Triggered when you store a module.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The ship from which the module was stored

  * `shipid` The ID of the ship from which the module was stored

  * `slot` The outfitting slot

  * `module` The module (object) being stored

  * `cost` The cost of storage (if any)

  * `engineermodificaiotns` The name of the modification blueprint

  * `replacementmodule` The module (object) replacement (if a core module)

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI module stored cost}` The cost of storage (if any)
  * `{TXT:EDDI module stored ship}` The ship from which the module was stored
  * `{INT:EDDI module stored shipid}` The ID of the ship from which the module was stored
  * `{TXT:EDDI module stored slot}` The outfitting slot

