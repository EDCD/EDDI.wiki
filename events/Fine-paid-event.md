Triggered when you pay a fine.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `amount` The amount of the fine paid

  * `brokerpercentage` Broker precentage fee (if paid via a Broker)

  * `legacy` True if the payment is for a legacy fine

When using this event in VoiceAttack the information about this event is available as follows


  * `{DEC:EDDI fine paid amount}` The amount of the fine paid
  * `{DEC:EDDI fine paid brokerpercentage}` Broker precentage fee (if paid via a Broker)
  * `{BOOL:EDDI fine paid legacy}` True if the payment is for a legacy fine

