Triggered when your fleet carrier performs a jump.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyId}*  - The numeric ID of the destination body, if any

  - *{event.bodyname}*  - The name of the destination body, if any

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.docked}*  - True if docked with the carrier as it jumps

  - *{event.id64}*  - Metadata encoded into the unique 64 bit ID for the star system.

  - *{event.id64.boxel}*  - Boxel data, as an object.

  - *{event.id64.boxel.boxelId}*  - The numeric boxel ID.

  - *{event.id64.boxel.boxelWidthLy}*  - Boxel width in light years.

  - *{event.id64.boxel.boxelX}*  - Boxel X coordinate.

  - *{event.id64.boxel.boxelY}*  - Boxel Y coordinate.

  - *{event.id64.boxel.boxelZ}*  - Boxel Z coordinate.

  - *{event.id64.massCode}*  - The mass code for the star system (ranging from 'H' to 'A' with 'H' tending to contain high mass star systems and 'A' tending to contain low mass systems).

  - *{event.id64.region}*  - Region data, as an object.

  - *{event.id64.region.regionId}*  - The stellar numeric region ID.

  - *{event.id64.region.regionName}*  - The stellar region name.

  - *{event.id64.sizeClass}*  - The integer equivalent of the mass code for the star system (ranging from 0 to 7 with 0 tending to contain high mass star systems and 7 tending to contain low mass systems).

  - *{event.originId64}*  - Metadata encoded into the unique 64 bit ID for the origin star system.

  - *{event.originId64.boxel}*  - Boxel data, as an object.

  - *{event.originId64.boxel.boxelId}*  - The numeric boxel ID.

  - *{event.originId64.boxel.boxelWidthLy}*  - Boxel width in light years.

  - *{event.originId64.boxel.boxelX}*  - Boxel X coordinate.

  - *{event.originId64.boxel.boxelY}*  - Boxel Y coordinate.

  - *{event.originId64.boxel.boxelZ}*  - Boxel Z coordinate.

  - *{event.originId64.massCode}*  - The mass code for the star system (ranging from 'H' to 'A' with 'H' tending to contain high mass star systems and 'A' tending to contain low mass systems).

  - *{event.originId64.region}*  - Region data, as an object.

  - *{event.originId64.region.regionId}*  - The stellar numeric region ID.

  - *{event.originId64.region.regionName}*  - The stellar region name.

  - *{event.originId64.sizeClass}*  - The integer equivalent of the mass code for the star system (ranging from 0 to 7 with 0 tending to contain high mass star systems and 7 tending to contain low mass systems).

  - *{event.originSystemAddress}*  - The numeric ID of the origin star system

  - *{event.originSystemName}*  - The name of the origin star system

  - *{event.shortname}*  - The short name of the destination body, if any

  - *{event.systemAddress}*  - The numeric system address of the destination star system

  - *{event.systemname}*  - The name of the destination star system


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier jump engaged)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI carrier jump engaged body id}* - The numeric ID of the destination body, if any

  - *{TXT:EDDI carrier jump engaged bodyname}* - The name of the destination body, if any

  - *{DEC:EDDI carrier jump engaged carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier jump engaged carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier jump engaged carrier type name}* - The localized name.

  - *{BOOL:EDDI carrier jump engaged docked}* - True if docked with the carrier as it jumps

  - *{INT:EDDI carrier jump engaged id64 boxel id}* - The numeric boxel ID.

  - *{INT:EDDI carrier jump engaged id64 boxel width ly}* - Boxel width in light years.

  - *{INT:EDDI carrier jump engaged id64 boxel x}* - Boxel X coordinate.

  - *{INT:EDDI carrier jump engaged id64 boxel y}* - Boxel Y coordinate.

  - *{INT:EDDI carrier jump engaged id64 boxel z}* - Boxel Z coordinate.

  - *{TXT:EDDI carrier jump engaged id64 mass code}* - The mass code for the star system (ranging from 'H' to 'A' with 'H' tending to contain high mass star systems and 'A' tending to contain low mass systems).

  - *{INT:EDDI carrier jump engaged id64 region id}* - The stellar numeric region ID.

  - *{TXT:EDDI carrier jump engaged id64 region name}* - The stellar region name.

  - *{INT:EDDI carrier jump engaged id64 size class}* - The integer equivalent of the mass code for the star system (ranging from 0 to 7 with 0 tending to contain high mass star systems and 7 tending to contain low mass systems).

  - *{INT:EDDI carrier jump engaged origin id64 boxel id}* - The numeric boxel ID.

  - *{INT:EDDI carrier jump engaged origin id64 boxel width ly}* - Boxel width in light years.

  - *{INT:EDDI carrier jump engaged origin id64 boxel x}* - Boxel X coordinate.

  - *{INT:EDDI carrier jump engaged origin id64 boxel y}* - Boxel Y coordinate.

  - *{INT:EDDI carrier jump engaged origin id64 boxel z}* - Boxel Z coordinate.

  - *{TXT:EDDI carrier jump engaged origin id64 mass code}* - The mass code for the star system (ranging from 'H' to 'A' with 'H' tending to contain high mass star systems and 'A' tending to contain low mass systems).

  - *{INT:EDDI carrier jump engaged origin id64 region id}* - The stellar numeric region ID.

  - *{TXT:EDDI carrier jump engaged origin id64 region name}* - The stellar region name.

  - *{INT:EDDI carrier jump engaged origin id64 size class}* - The integer equivalent of the mass code for the star system (ranging from 0 to 7 with 0 tending to contain high mass star systems and 7 tending to contain low mass systems).

  - *{DEC:EDDI carrier jump engaged origin system address}* - The numeric ID of the origin star system

  - *{TXT:EDDI carrier jump engaged origin system name}* - The name of the origin star system

  - *{TXT:EDDI carrier jump engaged shortname}* - The short name of the destination body, if any

  - *{DEC:EDDI carrier jump engaged system address}* - The numeric system address of the destination star system

  - *{TXT:EDDI carrier jump engaged systemname}* - The name of the destination star system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

