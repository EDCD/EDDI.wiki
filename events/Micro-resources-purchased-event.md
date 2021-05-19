Triggered when you buy micro resources.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `microresource` The name of the purchased micro resource

  * `category` The category of the purchased micro resource

  * `amount` The amount of the purchased micro resource

  * `price` The price paid per unit of the purchased micro resource

To respond to this event in VoiceAttack, create a command entitled ((EDDI micro resources purchased)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI micro resources purchased amount}` The amount of the purchased micro resource
  * `{TXT:EDDI micro resources purchased category}` The category of the purchased micro resource
  * `{TXT:EDDI micro resources purchased microresource}` The name of the purchased micro resource
  * `{INT:EDDI micro resources purchased price}` The price paid per unit of the purchased micro resource


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

