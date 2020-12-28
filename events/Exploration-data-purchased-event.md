Triggered when you purchase exploration data.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `system` The system for which the exploration data was purchased

  * `price` The price of the purchase

To respond to this event in VoiceAttack, create a command entitled ((EDDI exploration data purchased)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI exploration data purchased price}` The price of the purchase
  * `{TXT:EDDI exploration data purchased system}` The system for which the exploration data was purchased


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

