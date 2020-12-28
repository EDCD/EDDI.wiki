Triggered at startup, with basic information of the Passenger Manifest.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `passengers` The manifest of passengers on your ship

To respond to this event in VoiceAttack, create a command entitled ((EDDI passengers)). The event information can be accessed using the following VoiceAttack variables




For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

