Triggered when changing tax rates or reserve funds at your fleet carrier.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bankAvailableBalance}*  - Your fleet carrier's current available credits

  - *{event.bankBalance}*  - Your fleet carrier's current total credit balance

  - *{event.bankReservedBalance}*  - The current credit balance reserved for fleet carrier expenses

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.reservePercent}*  - The percentage of your carrier's credit balance reserved fleet carrier expenses

  - *{event.taxRate}*  - The overall tax rate of your fleet carrier


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier finance)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI carrier finance bank available balance}* - Your fleet carrier's current available credits

  - *{DEC:EDDI carrier finance bank balance}* - Your fleet carrier's current total credit balance

  - *{DEC:EDDI carrier finance bank reserved balance}* - The current credit balance reserved for fleet carrier expenses

  - *{DEC:EDDI carrier finance carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier finance carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier finance carrier type name}* - The localized name.

  - *{INT:EDDI carrier finance reserve percent}* - The percentage of your carrier's credit balance reserved fleet carrier expenses

  - *{INT:EDDI carrier finance tax rate}* - The overall tax rate of your fleet carrier


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

