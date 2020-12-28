Triggered when you pay a bounty.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `amount` The amount of the bounty paid

  * `brokerpercentage` Broker percentage (if paid via a Broker)

  * `allbounties` Whether this payment covers all current bounties (true or false)

  * `faction` The faction to which the bounty was paid

  * `shipid` The ship id of the ship associated with the fine

To respond to this event in VoiceAttack, create a command entitled ((EDDI bounty paid)). The event information can be accessed using the following VoiceAttack variables


  * `{BOOL:EDDI bounty paid allbounties}` Whether this payment covers all current bounties (true or false)
  * `{DEC:EDDI bounty paid amount}` The amount of the bounty paid
  * `{DEC:EDDI bounty paid brokerpercentage}` Broker percentage (if paid via a Broker)
  * `{TXT:EDDI bounty paid faction}` The faction to which the bounty was paid
  * `{INT:EDDI bounty paid shipid}` The ship id of the ship associated with the fine


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

