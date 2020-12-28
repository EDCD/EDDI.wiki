Triggered when contributing resources to an engineer in exchange for access.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `engineer` The name of the engineer with whom you have progressed

  * `contributiontype` The type of contribution (Commodity, Material)

  * `contribution` The resource contributed

  * `category` The category of the resource contributed

  * `amount` The amount contributed

  * `total` The current total contribution made to that engineer

To respond to this event in VoiceAttack, create a command entitled ((EDDI engineer contributed)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI engineer contributed amount}` The amount contributed
  * `{TXT:EDDI engineer contributed category}` The category of the resource contributed
  * `{TXT:EDDI engineer contributed contribution}` The resource contributed
  * `{TXT:EDDI engineer contributed contributiontype}` The type of contribution (Commodity, Material)
  * `{TXT:EDDI engineer contributed engineer}` The name of the engineer with whom you have progressed
  * `{INT:EDDI engineer contributed total}` The current total contribution made to that engineer


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

