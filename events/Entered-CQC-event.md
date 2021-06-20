Triggered when you enter CQC.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.commander}*  - The commander's name


To respond to this event in VoiceAttack, create a command entitled ((EDDI entered cqc)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI entered cqc commander}*  - The commander's name


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

