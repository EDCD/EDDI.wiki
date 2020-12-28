Triggered when you refine a commodity from the refinery.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `commodity` The name of the commodity refined

To respond to this event in VoiceAttack, create a command entitled ((EDDI commodity refined)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI commodity refined commodity}` The name of the commodity refined


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

