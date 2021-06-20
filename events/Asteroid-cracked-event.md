Triggered when you break up a 'Motherlode' asteroid for mining.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyname}*  - The name of the nearest body (normally the ring where the asteroid was found)


To respond to this event in VoiceAttack, create a command entitled ((EDDI asteroid cracked)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI asteroid cracked bodyname}*  - The name of the nearest body (normally the ring where the asteroid was found)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

