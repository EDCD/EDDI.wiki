Triggered when you request that your fleet carrier performs a jump.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `systemname` The name of the destination star system

  * `bodyname` The name of the destination body, if any

  * `shortname` The short name of the destination body, if any

To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier jump request)). The event information can be accessed using the following VoiceAttack variables


  * `{TXT:EDDI carrier jump request bodyname}` The name of the destination body, if any
  * `{TXT:EDDI carrier jump request shortname}` The short name of the destination body, if any
  * `{TXT:EDDI carrier jump request systemname}` The name of the destination star system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

