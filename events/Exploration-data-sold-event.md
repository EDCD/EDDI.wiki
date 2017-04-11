Triggered when you sell exploration data.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `systems` The systems for which the exploration data was sold

  * `firsts` The bodies which wre first discovereds

  * `reward` The reward for selling the exploration data

  * `bonus` The bonus for first discovereds

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI exploration data sold bonus}` The bonus for first discovereds
  * `{DEC:EDDI exploration data sold reward}` The reward for selling the exploration data

