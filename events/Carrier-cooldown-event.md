Triggered when you either were docked at a fleet carrier during a jump or are the fleet carrier owner and it completes its cooldown.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bodyId}*  - The numeric ID of the body nearest body to the carrier, if any, after a successful jump

  - *{event.bodyname}*  - The nearest body to the carrier, if any, after a successful jump

  - *{event.bodytype}*  - The type of the body nearest to the carrier, if any (Star, Planet. etc.), after a successful jump  (only available if docked during the jump)

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carriername}*  - The name of the carrier (only available if docked during a successful jump)

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.shortname}*  - The short name of the nearest body, if any, after a successful jump

  - *{event.systemAddress}*  - The numeric system address of the system in which the carrier is located after a successful jump

  - *{event.systemname}*  - The name of the system in which the carrier is located after a successful jump


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier cooldown)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI carrier cooldown body id}* - The numeric ID of the body nearest body to the carrier, if any, after a successful jump

  - *{TXT:EDDI carrier cooldown bodyname}* - The nearest body to the carrier, if any, after a successful jump

  - *{TXT:EDDI carrier cooldown bodytype}* - The type of the body nearest to the carrier, if any (Star, Planet. etc.), after a successful jump  (only available if docked during the jump)

  - *{DEC:EDDI carrier cooldown carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier cooldown carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier cooldown carrier type name}* - The localized name.

  - *{TXT:EDDI carrier cooldown carriername}* - The name of the carrier (only available if docked during a successful jump)

  - *{TXT:EDDI carrier cooldown shortname}* - The short name of the nearest body, if any, after a successful jump

  - *{DEC:EDDI carrier cooldown system address}* - The numeric system address of the system in which the carrier is located after a successful jump

  - *{TXT:EDDI carrier cooldown systemname}* - The name of the system in which the carrier is located after a successful jump


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

