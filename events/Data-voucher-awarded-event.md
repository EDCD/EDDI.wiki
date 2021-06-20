Triggered when you are awarded a data voucher.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.payeefaction}*  - The name of the faction awarding the voucher

  - *{event.reward}*  - The number of credits received

  - *{event.victimfaction}*  - The name of the faction whose data you scanned


To respond to this event in VoiceAttack, create a command entitled ((EDDI data voucher awarded)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI data voucher awarded payeefaction}*  - The name of the faction awarding the voucher

  - *{DEC:EDDI data voucher awarded reward}*  - The number of credits received

  - *{TXT:EDDI data voucher awarded victimfaction}*  - The name of the faction whose data you scanned


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

