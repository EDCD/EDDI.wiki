Triggered when your ship touches down on a planet's surface.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `systemname` The name of the star system where the ship has touched down

  * `bodyname` The name of the body where the ship has touched down

  * `longitude` The longitude from where the ship has touched down

  * `latitude` The latitude from where the ship has touched down

  * `playercontrolled` True if the ship is controlled by the player

  * `taxi` True if the ship is an Apex taxi

  * `multicrew` True if the ship is belongs to another player

  * `nearestdestination` The nearest location from where the ship has touched down

To respond to this event in VoiceAttack, create a command entitled ((EDDI touchdown)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI touchdown bodyname}` The name of the body where the ship has touched down
  * `{DEC:EDDI touchdown latitude}` The latitude from where the ship has touched down
  * `{DEC:EDDI touchdown longitude}` The longitude from where the ship has touched down
  * `{BOOL:EDDI touchdown multicrew}` True if the ship is belongs to another player
  * `{TXT:EDDI touchdown nearestdestination}` The nearest location from where the ship has touched down
  * `{BOOL:EDDI touchdown playercontrolled}` True if the ship is controlled by the player
  * `{TXT:EDDI touchdown systemname}` The name of the star system where the ship has touched down
  * `{BOOL:EDDI touchdown taxi}` True if the ship is an Apex taxi


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

