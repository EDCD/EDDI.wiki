Triggered when a ship's fighter is rebuilt in the hangar.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `loadout` The loadout of the fighter

  * `id` The fighter's id

To respond to this event in VoiceAttack, create a command entitled ((EDDI fighter rebuilt)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI fighter rebuilt id}` The fighter's id
  * `{TXT:EDDI fighter rebuilt loadout}` The loadout of the fighter


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

