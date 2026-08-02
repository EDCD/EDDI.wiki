Triggered when you purchase a fleet carrier.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.callsign}*  - The callsign (alphanumeric designation) of the carrier

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.price}*  - The purchase price of the carrier

  - *{event.systemAddress}*  - The numeric system address of the star system in which the carrier is located after purchase

  - *{event.systemname}*  - The name of the system in which the carrier is located after purchase


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier purchased)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI carrier purchased callsign}* - The callsign (alphanumeric designation) of the carrier

  - *{DEC:EDDI carrier purchased carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier purchased carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier purchased carrier type name}* - The localized name.

  - *{DEC:EDDI carrier purchased price}* - The purchase price of the carrier

  - *{DEC:EDDI carrier purchased system address}* - The numeric system address of the star system in which the carrier is located after purchase

  - *{TXT:EDDI carrier purchased systemname}* - The name of the system in which the carrier is located after purchase


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

