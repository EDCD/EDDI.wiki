Triggered when you apply a modification to a module.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `engineer` The name of the engineer applying the modification

  * `blueprint` The blueprint of the modification being applied

  * `level` The level of the modification being applied

To respond to this event in VoiceAttack, create a command entitled ((EDDI modification applied)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI modification applied blueprint}` The blueprint of the modification being applied
  * `{TXT:EDDI modification applied engineer}` The name of the engineer applying the modification
  * `{INT:EDDI modification applied level}` The level of the modification being applied

