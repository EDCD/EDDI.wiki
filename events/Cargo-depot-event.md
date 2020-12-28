Triggered when collecting or delivering cargo for a wing mission.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `missionid` The ID of the mission

  * `updatetype` The update type. One of: 'Collect', 'Deliver', 'WingUpdate'

  * `cargotype` The type of cargo (commodity)

  * `startmarketid` The Market ID of the 'collection' mission depot, 0 if not applicable

  * `endmarketid` The Market ID of the 'delivery' mission depot

  * `amount` The amount of cargo collected or delivered for this event

  * `collected` The total amount of cargo collected

  * `delivered` The total amount of cargo delivered

  * `totaltodeliver` The total amount of cargo to deliver to complete the mission

To respond to this event in VoiceAttack, create a command entitled ((EDDI cargo depot)). The event information can be accessed using the following VoiceAttack variables


  * `{INT:EDDI cargo depot amount}` The amount of cargo collected or delivered for this event
  * `{INT:EDDI cargo depot collected}` The total amount of cargo collected
  * `{INT:EDDI cargo depot delivered}` The total amount of cargo delivered
  * `{DEC:EDDI cargo depot endmarketid}` The Market ID of the 'delivery' mission depot
  * `{DEC:EDDI cargo depot missionid}` The ID of the mission
  * `{DEC:EDDI cargo depot startmarketid}` The Market ID of the 'collection' mission depot, 0 if not applicable
  * `{INT:EDDI cargo depot totaltodeliver}` The total amount of cargo to deliver to complete the mission
  * `{TXT:EDDI cargo depot updatetype}` The update type. One of: 'Collect', 'Deliver', 'WingUpdate'


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

