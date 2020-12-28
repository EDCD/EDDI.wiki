Triggered when you sell exploration data.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `systems` The systems for which the exploration data was sold

  * `reward` The reward for selling the exploration data

  * `bonus` The bonus for first discoveries

  * `total` The total credits received (after any wages paid to crew and including for example the 200% bonus if rank 5 with Li Yong Rui)

To respond to this event in VoiceAttack, create a command entitled ((EDDI exploration data sold)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI exploration data sold bonus}` The bonus for first discoveries
  * `{DEC:EDDI exploration data sold reward}` The reward for selling the exploration data
  * `{DEC:EDDI exploration data sold total}` The total credits received (after any wages paid to crew and including for example the 200% bonus if rank 5 with Li Yong Rui)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

