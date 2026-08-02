Triggered when your fleet carrier’s name is changed.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.callsign}*  - The callsign (alphanumeric designation) of your fleet carrier

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.name}*  - The new name of your fleet carrier


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier name changed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI carrier name changed callsign}* - The callsign (alphanumeric designation) of your fleet carrier

  - *{DEC:EDDI carrier name changed carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier name changed carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier name changed carrier type name}* - The localized name.

  - *{TXT:EDDI carrier name changed name}* - The new name of your fleet carrier


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

