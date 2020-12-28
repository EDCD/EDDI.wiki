Triggered when you obtain the loadout of your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The ship model

  * `shipid` The ID of the ship

  * `shipname` The name of the ship

  * `shipident` The identification string of the ship

  * `hullvalue` The value of the ship's hull (less modules)

  * `modulesvalue` The value of the ship's modules (less hull)

  * `value` The total value of the ship (hull + modules)

  * `hullhealth` The health of the ship's hull

  * `unladenmass` The unladen mass of the ship

  * `maxjumprange` The max unlaiden jump range of the ship

  * `optimalmass` The optimal mass value of the frame shift drive

  * `rebuy` The rebuy value of the ship

  * `hot` True if the ship is `hot`

  * `paintjob` The paintjob of the ship

  * `compartments` The compartments of the ship

  * `hardpoints` The hardpoints of the ship

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship loadout)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI ship loadout hot}` True if the ship is `hot`
  * `{DEC:EDDI ship loadout hullhealth}` The health of the ship's hull
  * `{DEC:EDDI ship loadout hullvalue}` The value of the ship's hull (less modules)
  * `{DEC:EDDI ship loadout maxjumprange}` The max unlaiden jump range of the ship
  * `{DEC:EDDI ship loadout modulesvalue}` The value of the ship's modules (less hull)
  * `{DEC:EDDI ship loadout optimalmass}` The optimal mass value of the frame shift drive
  * `{TXT:EDDI ship loadout paintjob}` The paintjob of the ship
  * `{DEC:EDDI ship loadout rebuy}` The rebuy value of the ship
  * `{TXT:EDDI ship loadout ship}` The ship model
  * `{INT:EDDI ship loadout shipid}` The ID of the ship
  * `{TXT:EDDI ship loadout shipident}` The identification string of the ship
  * `{TXT:EDDI ship loadout shipname}` The name of the ship
  * `{DEC:EDDI ship loadout unladenmass}` The unladen mass of the ship
  * `{DEC:EDDI ship loadout value}` The total value of the ship (hull + modules)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

