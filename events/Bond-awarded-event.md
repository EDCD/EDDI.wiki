Triggered when you are awarded a combat bond.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.awardingfaction}*  - The name of the faction awarding the bond

  - *{event.reward}*  - The number of credits received

  - *{event.victimfaction}*  - The name of the faction whose ship you destroyed


To respond to this event in VoiceAttack, create a command entitled ((EDDI bond awarded)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI bond awarded awardingfaction}*  - The name of the faction awarding the bond

  - *{DEC:EDDI bond awarded reward}*  - The number of credits received

  - *{TXT:EDDI bond awarded victimfaction}*  - The name of the faction whose ship you destroyed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

