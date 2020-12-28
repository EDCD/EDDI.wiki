Triggered when you redeem a trade voucher.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `rewards` The rewards obtained broken down by faction

  * `amount` The amount rewarded (after any broker fees)

  * `brokerpercentage` Broker precentage fee (if paid via a Broker)

To respond to this event in VoiceAttack, create a command entitled ((EDDI trade voucher redeemed)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI trade voucher redeemed amount}` The amount rewarded (after any broker fees)
  * `{DEC:EDDI trade voucher redeemed brokerpercentage}` Broker precentage fee (if paid via a Broker)


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

