Triggered when you store a module.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.cost}*  - The cost of storage (if any)

  - *{event.engineermodifications}*  - The name of the modification blueprint

  - *{event.module}*  - The module (object) being stored

  - *{event.module.ammoinclip}* 

  - *{event.module.ammoinhopper}* 

  - *{event.module.class}* 

  - *{event.module.clipcapacity}* 

  - *{event.module.enabled}* 

  - *{event.module.engineerlevel}* 

  - *{event.module.engineerquality}* 

  - *{event.module.grade}* 

  - *{event.module.health}* 

  - *{event.module.hoppercapacity}* 

  - *{event.module.hot}* 

  - *{event.module.invariantName}* 

  - *{event.module.modification}* 

  - *{event.module.modified}* 

  - *{event.module.mount}* 

  - *{event.module.name}* 

  - *{event.module.position}* 

  - *{event.module.power}* 

  - *{event.module.price}* 

  - *{event.module.priority}* 

  - *{event.module.ShipId}* 

  - *{event.module.value}* 

  - *{event.replacementmodule}*  - The module (object) replacement (if a core module)

  - *{event.replacementmodule.ammoinclip}* 

  - *{event.replacementmodule.ammoinhopper}* 

  - *{event.replacementmodule.class}* 

  - *{event.replacementmodule.clipcapacity}* 

  - *{event.replacementmodule.enabled}* 

  - *{event.replacementmodule.engineerlevel}* 

  - *{event.replacementmodule.engineerquality}* 

  - *{event.replacementmodule.grade}* 

  - *{event.replacementmodule.health}* 

  - *{event.replacementmodule.hoppercapacity}* 

  - *{event.replacementmodule.hot}* 

  - *{event.replacementmodule.invariantName}* 

  - *{event.replacementmodule.modification}* 

  - *{event.replacementmodule.modified}* 

  - *{event.replacementmodule.mount}* 

  - *{event.replacementmodule.name}* 

  - *{event.replacementmodule.position}* 

  - *{event.replacementmodule.power}* 

  - *{event.replacementmodule.price}* 

  - *{event.replacementmodule.priority}* 

  - *{event.replacementmodule.ShipId}* 

  - *{event.replacementmodule.value}* 

  - *{event.ship}*  - The ship from which the module was stored

  - *{event.shipid}*  - The ID of the ship from which the module was stored

  - *{event.slot}*  - The outfitting slot


To respond to this event in VoiceAttack, create a command entitled ((EDDI module stored)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI module stored cost}*  - The cost of storage (if any)

  - *{TXT:EDDI module stored engineermodifications}*  - The name of the modification blueprint

  - *{INT:EDDI module stored module ammoinclip}* 

  - *{INT:EDDI module stored module ammoinhopper}* 

  - *{INT:EDDI module stored module class}* 

  - *{INT:EDDI module stored module clipcapacity}* 

  - *{BOOL:EDDI module stored module enabled}* 

  - *{INT:EDDI module stored module engineerlevel}* 

  - *{DEC:EDDI module stored module engineerquality}* 

  - *{TXT:EDDI module stored module grade}* 

  - *{DEC:EDDI module stored module health}* 

  - *{INT:EDDI module stored module hoppercapacity}* 

  - *{BOOL:EDDI module stored module hot}* 

  - *{TXT:EDDI module stored module invariant name}* 

  - *{TXT:EDDI module stored module modification}* 

  - *{BOOL:EDDI module stored module modified}* 

  - *{TXT:EDDI module stored module mount}* 

  - *{TXT:EDDI module stored module name}* 

  - *{INT:EDDI module stored module position}* 

  - *{DEC:EDDI module stored module power}* 

  - *{DEC:EDDI module stored module price}* 

  - *{INT:EDDI module stored module priority}* 

  - *{INT:EDDI module stored module ship id}* 

  - *{DEC:EDDI module stored module value}* 

  - *{INT:EDDI module stored replacementmodule ammoinclip}* 

  - *{INT:EDDI module stored replacementmodule ammoinhopper}* 

  - *{INT:EDDI module stored replacementmodule class}* 

  - *{INT:EDDI module stored replacementmodule clipcapacity}* 

  - *{BOOL:EDDI module stored replacementmodule enabled}* 

  - *{INT:EDDI module stored replacementmodule engineerlevel}* 

  - *{DEC:EDDI module stored replacementmodule engineerquality}* 

  - *{TXT:EDDI module stored replacementmodule grade}* 

  - *{DEC:EDDI module stored replacementmodule health}* 

  - *{INT:EDDI module stored replacementmodule hoppercapacity}* 

  - *{BOOL:EDDI module stored replacementmodule hot}* 

  - *{TXT:EDDI module stored replacementmodule invariant name}* 

  - *{TXT:EDDI module stored replacementmodule modification}* 

  - *{BOOL:EDDI module stored replacementmodule modified}* 

  - *{TXT:EDDI module stored replacementmodule mount}* 

  - *{TXT:EDDI module stored replacementmodule name}* 

  - *{INT:EDDI module stored replacementmodule position}* 

  - *{DEC:EDDI module stored replacementmodule power}* 

  - *{DEC:EDDI module stored replacementmodule price}* 

  - *{INT:EDDI module stored replacementmodule priority}* 

  - *{INT:EDDI module stored replacementmodule ship id}* 

  - *{DEC:EDDI module stored replacementmodule value}* 

  - *{TXT:EDDI module stored ship}*  - The ship from which the module was stored

  - *{INT:EDDI module stored shipid}*  - The ID of the ship from which the module was stored

  - *{TXT:EDDI module stored slot}*  - The outfitting slot


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

