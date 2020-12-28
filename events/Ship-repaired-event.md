Triggered when you repair your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `items` The non-module items repaired (e.g. 'All', 'Ship Integrity', 'Hull', 'Paint')

  * `modules` Module objects representing module items repaired

  * `price` The price of the repair

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship repaired)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI ship repaired price}` The price of the repair


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

