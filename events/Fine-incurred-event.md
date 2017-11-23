Triggered when your incur a fine.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `crimetype` The type of crime committed

  * `crime` The decription of the crime committed

  * `victim` The name of the victim of the crime

  * `faction` The name of the faction issuing the fine

  * `bounty` The number of credits issued as the fine

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI fine incurred crime}` The decription of the crime committed
  * `{TXT:EDDI fine incurred crimetype}` The type of crime committed
  * `{TXT:EDDI fine incurred faction}` The name of the faction issuing the fine
  * `{TXT:EDDI fine incurred victim}` The name of the victim of the crime

