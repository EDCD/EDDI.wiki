Triggered when the player selects a target.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `targetlocked` True when a ship has been targeted. False when a target has been lost/deselected

  * `ship` the model of the ship

  * `scanstage` the stage of the ship scan (e.g. 0, 1, 2, or 3)

  * `name` The name of the pilot

  * `rank` The rank of the pilot

  * `faction` The faction of the pilot

  * `power` The aligned power of the pilot (if player is pledged)

  * `legalstatus` The legal status of the pilot

  * `shieldhealth` The health of the shields

  * `hullhealth` The health of the hull

  * `subsystem` The subsystem targeted

  * `subsystemhealth` The health of the subsystem targeted

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship targeted)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI ship targeted faction}` The faction of the pilot
  * `{DEC:EDDI ship targeted hullhealth}` The health of the hull
  * `{TXT:EDDI ship targeted legalstatus}` The legal status of the pilot
  * `{TXT:EDDI ship targeted name}` The name of the pilot
  * `{TXT:EDDI ship targeted power}` The aligned power of the pilot (if player is pledged)
  * `{TXT:EDDI ship targeted rank}` The rank of the pilot
  * `{INT:EDDI ship targeted scanstage}` the stage of the ship scan (e.g. 0, 1, 2, or 3)
  * `{DEC:EDDI ship targeted shieldhealth}` The health of the shields
  * `{TXT:EDDI ship targeted ship}` the model of the ship
  * `{TXT:EDDI ship targeted subsystem}` The subsystem targeted
  * `{DEC:EDDI ship targeted subsystemhealth}` The health of the subsystem targeted
  * `{BOOL:EDDI ship targeted targetlocked}` True when a ship has been targeted. False when a target has been lost/deselected


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

