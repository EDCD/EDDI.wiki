Triggered when you repair your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `item` Either 'All', 'Ship Integrity', 'Hull', 'Paint', the name of the item repaired (if repairing one item), or nothing (if repairing multiple items)

  * `items` The items repaired (if repairing multiple items)

  * `module` a module object representing the item repaired

  * `modules` module objects representing the items repaired (if repairing multiple items)

  * `price` The price of the repair

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship repaired)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI ship repaired item}` Either 'All', 'Ship Integrity', 'Hull', 'Paint', the name of the item repaired (if repairing one item), or nothing (if repairing multiple items)
  * `{DEC:EDDI ship repaired price}` The price of the repair

