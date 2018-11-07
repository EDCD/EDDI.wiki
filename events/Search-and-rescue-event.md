Triggered when delivering items to a Search and Rescue contact.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodity` The item recovered (this is an object)

  * `amount` The amount of the item recovered

  * `reward` The monetary reward for completing the search and rescue

When using this event in VoiceAttack the information about this event is available as follows


  * `{INT:EDDI search and rescue amount}` The amount of the item recovered
  * `{DEC:EDDI search and rescue reward}` The monetary reward for completing the search and rescue

