Triggered when a cargo scan on your ship by an NPC is detected.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.by}*  - The localized source of the cargo scan (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{event.by_invariant}*  - The invariant source of the cargo scan (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{event.from}*  - The name of the source attempting the cargo scan


To respond to this event in VoiceAttack, create a command entitled ((EDDI npc cargo scan commenced)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI npc cargo scan commenced by}*  - The localized source of the cargo scan (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{TXT:EDDI npc cargo scan commenced by invariant}*  - The invariant source of the cargo scan (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{TXT:EDDI npc cargo scan commenced from}*  - The name of the source attempting the cargo scan


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

