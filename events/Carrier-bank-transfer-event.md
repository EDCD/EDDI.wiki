Triggered when you transfer money to or from your fleet carrier.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.bankBalance}*  - The fleet carrier's updated credit balance

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.cmdrBalance}*  - Your updated credit balance

  - *{event.deposit}*  - The amount deposited with the fleet carrier

  - *{event.withdrawal}*  - The amount withdrawn from the fleet carrier


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier bank transfer)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI carrier bank transfer bank balance}* - The fleet carrier's updated credit balance

  - *{DEC:EDDI carrier bank transfer carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier bank transfer carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier bank transfer carrier type name}* - The localized name.

  - *{DEC:EDDI carrier bank transfer cmdr balance}* - Your updated credit balance

  - *{DEC:EDDI carrier bank transfer deposit}* - The amount deposited with the fleet carrier

  - *{DEC:EDDI carrier bank transfer withdrawal}* - The amount withdrawn from the fleet carrier


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

