Triggered when an interdiction attempt on your ship by an NPC is detected.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.by}*  - The localized source of the interdiction (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{event.by_invariant}*  - The invariant source of the interdiction (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{event.from}*  - The name of the source attempting the interdiction


To respond to this event in VoiceAttack, create a command entitled ((EDDI npc interdiction commenced)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI npc interdiction commenced by}*  - The localized source of the interdiction (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{TXT:EDDI npc interdiction commenced by invariant}*  - The invariant source of the interdiction (Pirate, Military, Bounty hunter, Cargo hunter, etc)

  - *{TXT:EDDI npc interdiction commenced from}*  - The name of the source attempting the interdiction


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

