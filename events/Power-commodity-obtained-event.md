Triggered when a commander obtains a commodity from a power.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `power` The name of the power for which the commander is obtaining the commodity

  * `commodity` The name of the commodity the commander is obtaining

  * `amount` The amount of the commodity the commander is obtaining

To respond to this event in VoiceAttack, create a command entitled ((EDDI power commodity obtained)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI power commodity obtained amount}` The amount of the commodity the commander is obtaining
  * `{TXT:EDDI power commodity obtained commodity}` The name of the commodity the commander is obtaining
  * `{TXT:EDDI power commodity obtained power}` The name of the power for which the commander is obtaining the commodity


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

