Triggered launch a limpet from your ship.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.kind}*  - The kind of limpet launched from the limpet launcher


To respond to this event in VoiceAttack, create a command entitled ((EDDI limpet launched)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI limpet launched kind}*  - The kind of limpet launched from the limpet launcher


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

