Triggered when you send a message.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.message}*  - The message

  - *{event.to}*  - The name of the player to which the message was sent


To respond to this event in VoiceAttack, create a command entitled ((EDDI message sent)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI message sent message}*  - The message

  - *{TXT:EDDI message sent to}*  - The name of the player to which the message was sent


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

