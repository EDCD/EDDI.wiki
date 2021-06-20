Triggered when you refine a commodity from the refinery.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.commodity}*  - The name of the refined commodity


To respond to this event in VoiceAttack, create a command entitled ((EDDI commodity refined)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI commodity refined commodity}*  - The name of the refined commodity


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

