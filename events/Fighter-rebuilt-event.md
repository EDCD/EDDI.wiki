Triggered when a ship's fighter is rebuilt in the hangar.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `loadout` The loadout of the fighter

To respond to this event in VoiceAttack, create a command entitled ((EDDI fighter rebuilt)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI fighter rebuilt loadout}` The loadout of the fighter

