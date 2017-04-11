Triggered when you purchase trade data.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `system` The system for which trade data was purchased

  * `price` The price of the purchase

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI trade data purchased price}` The price of the purchase
  * `{TXT:EDDI trade data purchased system}` The system for which trade data was purchased

