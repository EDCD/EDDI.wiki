Triggered when you launch an SRV from your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `loadout` The SRV's loadout

  * `playercontrolled` True if the SRV is controlled by the player

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI srv launched loadout}` The SRV's loadout
  * `{BOOL:EDDI srv launched playercontrolled}` True if the SRV is controlled by the player

