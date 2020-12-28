Triggered when you receive a message.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `from` The name of the source who sent the message

  * `player` True if the sender is a player

  * `source` The source of the transmission

  * `channel` The channel in which the message came (e.g. direct, local, multicrew, wing, squadron, starsystem, npc)

  * `message` The message

To respond to this event in VoiceAttack, create a command entitled ((EDDI message received)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI message received channel}` The channel in which the message came (e.g. direct, local, multicrew, wing, squadron, starsystem, npc)
  * `{TXT:EDDI message received from}` The name of the source who sent the message
  * `{TXT:EDDI message received message}` The message
  * `{BOOL:EDDI message received player}` True if the sender is a player
  * `{TXT:EDDI message received source}` The source of the transmission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

