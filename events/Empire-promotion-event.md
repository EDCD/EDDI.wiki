Triggered when your rank increases with the Empire.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `rank` The commander's new Empire rank

  * `femininerank` The feminine form of the commander's new Empire rank

  * `rating` The commander's new Federation rank level / rating (as an integer)

To respond to this event in VoiceAttack, create a command entitled ((EDDI empire promotion)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI empire promotion femininerank}` The feminine form of the commander's new Empire rank
  * `{TXT:EDDI empire promotion rank}` The commander's new Empire rank
  * `{INT:EDDI empire promotion rating}` The commander's new Federation rank level / rating (as an integer)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

