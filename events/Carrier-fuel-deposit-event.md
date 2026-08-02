Triggered when depositing fuel at your fleet carrier.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.amount}*  - The amount of tritium fuel added to your fleet carrier

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.total}*  - The total tritium fuel in your fleet carrier's fuel tank


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier fuel deposit)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{INT:EDDI carrier fuel deposit amount}* - The amount of tritium fuel added to your fleet carrier

  - *{DEC:EDDI carrier fuel deposit carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier fuel deposit carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier fuel deposit carrier type name}* - The localized name.

  - *{INT:EDDI carrier fuel deposit total}* - The total tritium fuel in your fleet carrier's fuel tank


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

