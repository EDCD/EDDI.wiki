Triggered when scanning some types of data links.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.datalinktype}*  - The type of Data Link scanned


To respond to this event in VoiceAttack, create a command entitled ((EDDI data scanned)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI data scanned datalinktype}*  - The type of Data Link scanned


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

