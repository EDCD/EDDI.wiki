Triggered when the player selects a non-Thargoid target.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bounty}*  - The bounty being offered by system authorities for destruction of the ship (at scan state 3)

  - *{event.faction}*  - The faction of the pilot (at scan state 3)

  - *{event.hullhealth}*  - The health of the hull (at scan state 2+)

  - *{event.legalstatus}*  - The legal status of the pilot (at scan state 3)

  - *{event.name}*  - The name of the pilot (at scan state 1+)

  - *{event.power}*  - The aligned power of the pilot (if player is pledged) (at scan state 3)

  - *{event.rank}*  - The rank of the pilot (at scan state 1+)

  - *{event.scanstage}*  - the stage of the ship scan (e.g. 0, 1, 2, or 3)

  - *{event.shieldhealth}*  - The health of the shields (at scan state 2+)

  - *{event.ship}*  - the model of the ship

  - *{event.subsystem}*  - The subsystem targeted (at scan state 3)

  - *{event.subsystemhealth}*  - The health of the subsystem targeted (at scan state 3)

  - *{event.targetlocked}*  - True when a ship has been targeted. False when a target has been lost/deselected


To respond to this event in VoiceAttack, create a command entitled ((EDDI ship targeted)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI ship targeted bounty}*  - The bounty being offered by system authorities for destruction of the ship (at scan state 3)

  - *{TXT:EDDI ship targeted faction}*  - The faction of the pilot (at scan state 3)

  - *{DEC:EDDI ship targeted hullhealth}*  - The health of the hull (at scan state 2+)

  - *{TXT:EDDI ship targeted legalstatus}*  - The legal status of the pilot (at scan state 3)

  - *{TXT:EDDI ship targeted name}*  - The name of the pilot (at scan state 1+)

  - *{TXT:EDDI ship targeted power}*  - The aligned power of the pilot (if player is pledged) (at scan state 3)

  - *{TXT:EDDI ship targeted rank}*  - The rank of the pilot (at scan state 1+)

  - *{INT:EDDI ship targeted scanstage}*  - the stage of the ship scan (e.g. 0, 1, 2, or 3)

  - *{DEC:EDDI ship targeted shieldhealth}*  - The health of the shields (at scan state 2+)

  - *{TXT:EDDI ship targeted ship}*  - the model of the ship

  - *{TXT:EDDI ship targeted subsystem}*  - The subsystem targeted (at scan state 3)

  - *{DEC:EDDI ship targeted subsystemhealth}*  - The health of the subsystem targeted (at scan state 3)

  - *{BOOL:EDDI ship targeted targetlocked}*  - True when a ship has been targeted. False when a target has been lost/deselected


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

