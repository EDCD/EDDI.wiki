Triggered when you incur a fine.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `crimetype` The type of crime committed

  * `crime` The decription of the crime committed

  * `victim` The name of the victim of the crime

  * `faction` The name of the faction issuing the fine

  * `fine` The number of credits issued as the fine

To respond to this event in VoiceAttack, create a command entitled ((EDDI fine incurred)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI fine incurred crime}` The decription of the crime committed
  * `{TXT:EDDI fine incurred crimetype}` The type of crime committed
  * `{TXT:EDDI fine incurred faction}` The name of the faction issuing the fine
  * `{DEC:EDDI fine incurred fine}` The number of credits issued as the fine
  * `{TXT:EDDI fine incurred victim}` The name of the victim of the crime


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

