Triggered when you rename a ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The model of the ship that was renamed

  * `shipid` The ID of the ship that was renamed

  * `name` The new name of the ship

  * `ident` The new ident of the ship

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI ship renamed ident}` The new ident of the ship
  * `{TXT:EDDI ship renamed name}` The new name of the ship
  * `{TXT:EDDI ship renamed ship}` The model of the ship that was renamed
  * `{INT:EDDI ship renamed shipid}` The ID of the ship that was renamed

