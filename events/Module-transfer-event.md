Triggered when you transfer a module from storage at another station.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.module}*  - The module (object) being transferred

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

  - *{event.ship}*  - The ship you are in when you request the transfer

  - *{event.shipid}*  - The ID of the ship you are in when you request the transfer

  - *{event.transfercost}*  - The cost for the module transfer

  - *{event.transfertime}*  - The time until the module arrives (in seconds)


To respond to this event in VoiceAttack, create a command entitled ((EDDI module transfer)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI module transfer module ammoinclip}* 

  - *{INT:EDDI module transfer module ammoinhopper}* 

  - *{INT:EDDI module transfer module class}* 

  - *{INT:EDDI module transfer module clipcapacity}* 

  - *{BOOL:EDDI module transfer module enabled}* 

  - *{INT:EDDI module transfer module engineerlevel}* 

  - *{DEC:EDDI module transfer module engineerquality}* 

  - *{TXT:EDDI module transfer module grade}* 

  - *{DEC:EDDI module transfer module health}* 

  - *{INT:EDDI module transfer module hoppercapacity}* 

  - *{BOOL:EDDI module transfer module hot}* 

  - *{TXT:EDDI module transfer module invariant name}* 

  - *{TXT:EDDI module transfer module modification}* 

  - *{BOOL:EDDI module transfer module modified}* 

  - *{TXT:EDDI module transfer module mount}* 

  - *{TXT:EDDI module transfer module name}* 

  - *{INT:EDDI module transfer module position}* 

  - *{DEC:EDDI module transfer module power}* 

  - *{DEC:EDDI module transfer module price}* 

  - *{INT:EDDI module transfer module priority}* 

  - *{INT:EDDI module transfer module ship id}* 

  - *{DEC:EDDI module transfer module value}* 

  - *{TXT:EDDI module transfer ship}*  - The ship you are in when you request the transfer

  - *{INT:EDDI module transfer shipid}*  - The ID of the ship you are in when you request the transfer

  - *{DEC:EDDI module transfer transfercost}*  - The cost for the module transfer

  - *{DEC:EDDI module transfer transfertime}*  - The time until the module arrives (in seconds)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

