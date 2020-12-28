Triggered when delivering items to a Search and Rescue contact.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodity` The commodity (object) recovered

  * `localizedcommodityname` The localized name of the commodity recovered

  * `amount` The amount of the item recovered

  * `reward` The monetary reward for completing the search and rescue

To respond to this event in VoiceAttack, create a command entitled ((EDDI search and rescue)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI search and rescue amount}` The amount of the item recovered
  * `{TXT:EDDI search and rescue localizedcommodityname}` The localized name of the commodity recovered
  * `{DEC:EDDI search and rescue reward}` The monetary reward for completing the search and rescue


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

