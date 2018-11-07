Triggered when selling a module in storage at another station.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `ship` The ship from which the module was sold

  * `shipid` The ID of the ship from which the module was sold

  * `module` The module (object) being sold

  * `price` The price of the module being sold

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI module sold remote price}` The price of the module being sold
  * `{TXT:EDDI module sold remote ship}` The ship from which the module was sold
  * `{INT:EDDI module sold remote shipid}` The ID of the ship from which the module was sold

