Triggered when you are awarded a combat bond.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `awardingfaction` The name of the faction awarding the bond

  * `victimfaction` The name of the faction whose ship you destroyed

  * `reward` The number of credits received

To respond to this event in VoiceAttack, create a command entitled ((EDDI bond awarded)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI bond awarded awardingfaction}` The name of the faction awarding the bond
  * `{DEC:EDDI bond awarded reward}` The number of credits received
  * `{TXT:EDDI bond awarded victimfaction}` The name of the faction whose ship you destroyed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

