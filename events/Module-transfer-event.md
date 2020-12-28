Triggered when you transfer a module from storage at another station.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The ship you are in when you request the transfer

  * `shipid` The ID of the ship you are in when you request the transfer

  * `module` The module (object) being transferred

  * `transfercost` The cost for the module transfer

  * `transfertime` The time until the module arrives (in seconds)

To respond to this event in VoiceAttack, create a command entitled ((EDDI module transfer)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI module transfer ship}` The ship you are in when you request the transfer
  * `{INT:EDDI module transfer shipid}` The ID of the ship you are in when you request the transfer
  * `{DEC:EDDI module transfer transfercost}` The cost for the module transfer
  * `{DEC:EDDI module transfer transfertime}` The time until the module arrives (in seconds)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

