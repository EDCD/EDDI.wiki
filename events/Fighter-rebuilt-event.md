Triggered when a ship's fighter is rebuilt in the hangar.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.id}*  - The fighter's id

  - *{event.loadout}*  - The loadout of the fighter


To respond to this event in VoiceAttack, create a command entitled ((EDDI fighter rebuilt)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI fighter rebuilt id}*  - The fighter's id

  - *{TXT:EDDI fighter rebuilt loadout}*  - The loadout of the fighter


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

