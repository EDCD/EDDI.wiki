Lists the contents of your backpack when you disembark.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `components` The components that you are carrying (as a list of objects with `name` and `amount` properties)

  * `consumables` The consumables that you are carrying (as a list of objects with `name` and `amount` properties)

  * `data` The data that you are carrying (as a list of objects with `name` and `amount` properties)

  * `items` The items that you are carrying (as a list of objects with `name` and `amount` properties)

To respond to this event in VoiceAttack, create a command entitled ((EDDI backpack materials)). The event information can be accessed using the following VoiceAttack variables




For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

