Triggered when you approach a settlement.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `name` The name of the settlement

To respond to this event in VoiceAttack, create a command entitled ((EDDI settlement approached)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI settlement approached name}` The name of the settlement

