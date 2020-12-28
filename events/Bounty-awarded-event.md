Triggered when you are awarded a bounty.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `target` The name of the pilot or ship you destroyed (if applicable)

  * `faction` The name of the faction whose ship you destroyed

  * `reward` The total number of credits obtained for destroying the ship

  * `rewards` The rewards obtained for destroying the ship

  * `shared` True if the rewards have been shared with wing-mates

To respond to this event in VoiceAttack, create a command entitled ((EDDI bounty awarded)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI bounty awarded faction}` The name of the faction whose ship you destroyed
  * `{DEC:EDDI bounty awarded reward}` The total number of credits obtained for destroying the ship
  * `{BOOL:EDDI bounty awarded shared}` True if the rewards have been shared with wing-mates
  * `{TXT:EDDI bounty awarded target}` The name of the pilot or ship you destroyed (if applicable)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

