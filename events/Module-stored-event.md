Triggered when you store a module.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The ship from which the module was stored

  * `shipid` The ID of the ship from which the module was stored

  * `slot` The outfitting slot

  * `module` The module (object) being stored

  * `cost` The cost of storage (if any)

  * `engineermodifications` The name of the modification blueprint

  * `replacementmodule` The module (object) replacement (if a core module)

To respond to this event in VoiceAttack, create a command entitled ((EDDI module stored)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI module stored cost}` The cost of storage (if any)
  * `{TXT:EDDI module stored engineermodifications}` The name of the modification blueprint
  * `{TXT:EDDI module stored ship}` The ship from which the module was stored
  * `{INT:EDDI module stored shipid}` The ID of the ship from which the module was stored
  * `{TXT:EDDI module stored slot}` The outfitting slot


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

