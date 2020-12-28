Triggered when your trade rank increases.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `rating` The commander's new trade rating

To respond to this event in VoiceAttack, create a command entitled ((EDDI trade promotion)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI trade promotion rating}` The commander's new trade rating


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

