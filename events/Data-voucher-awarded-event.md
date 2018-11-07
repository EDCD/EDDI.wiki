Triggered when you are awarded a data voucher.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `reward` The number of credits received

  * `victimfaction` The name of the faction whose data you scanned

  * `payeefaction` The name of the faction awarding the voucher

When using this event in VoiceAttack the information about this event is available as follows


  * `{TXT:EDDI data voucher awarded payeefaction}` The name of the faction awarding the voucher
  * `{DEC:EDDI data voucher awarded reward}` The number of credits received
  * `{TXT:EDDI data voucher awarded victimfaction}` The name of the faction whose data you scanned

