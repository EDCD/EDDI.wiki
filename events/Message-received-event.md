Triggered when you receive a message.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `from` The name of the pilot who sent the message

  * `player` True if the sender is a player

  * `source` The source of the transmission (NPC, Police, Station, Crew member, Commander)

  * `channel` The channel in which the message came (direct, local, wing)

  * `message` The message

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI message received channel}` The channel in which the message came (direct, local, wing)
  * `{TXT:EDDI message received from}` The name of the pilot who sent the message
  * `{TXT:EDDI message received message}` The message
  * `{TXT:EDDI message received source}` The source of the transmission (NPC, Police, Station, Crew member, Commander)
  * `{BOOL:EDDI message received player}` True if the sender is a player

