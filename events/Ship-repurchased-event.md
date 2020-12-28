Triggered when you repurchase your ship.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `price` The price of repurchasing your ship

To respond to this event in VoiceAttack, create a command entitled ((EDDI ship repurchased)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI ship repurchased price}` The price of repurchasing your ship


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

