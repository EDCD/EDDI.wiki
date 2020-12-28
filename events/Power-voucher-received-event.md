Triggered when a commander turns in combat vouchers against an opposing power.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `power` The name of the power against which this commander is turning in the vouchers

  * `systems` The systems for which the commander is turning in the vouchers

To respond to this event in VoiceAttack, create a command entitled ((EDDI power voucher received)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI power voucher received power}` The name of the power against which this commander is turning in the vouchers


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

