Triggered when you are awarded merits by your pledged Powerplay power.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.gained}*  - The merits awarded for completing a powerplay objective

  - *{event.power}*  - The name of the powerplay power to whom the commander is pledged

  - *{event.total}*  - Your total accumulated merits


To respond to this event in VoiceAttack, create a command entitled ((EDDI power merits)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI power merits gained}*  - The merits awarded for completing a powerplay objective

  - *{TXT:EDDI power merits power}*  - The name of the powerplay power to whom the commander is pledged

  - *{INT:EDDI power merits total}*  - Your total accumulated merits


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

