Triggered when you receive a message.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `from` The name of the source who sent the message

  * `player` True if the sender is a player

  * `source` The localized source of the transmission

  * `source_invariant` The invariant source of the transmission

  * `channel` The localized channel in which the message came (i.e. friend, local, multicrew, npc, player, squadron, starsystem, voicechat, wing)

  * `channel_invariant` The invariant channel in which the message came (i.e. friend, local, multicrew, npc, player, squadron, starsystem, voicechat, wing)

  * `message` The message

To respond to this event in VoiceAttack, create a command entitled ((EDDI message received)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI message received channel}` The localized channel in which the message came (i.e. friend, local, multicrew, npc, player, squadron, starsystem, voicechat, wing)
  * `{TXT:EDDI message received channel_invariant}` The invariant channel in which the message came (i.e. friend, local, multicrew, npc, player, squadron, starsystem, voicechat, wing)
  * `{TXT:EDDI message received from}` The name of the source who sent the message
  * `{TXT:EDDI message received message}` The message
  * `{BOOL:EDDI message received player}` True if the sender is a player
  * `{TXT:EDDI message received source}` The localized source of the transmission
  * `{TXT:EDDI message received source_invariant}` The invariant source of the transmission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

