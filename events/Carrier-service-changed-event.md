Triggered when you change the services available at your fleet carrier.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.crew}*  - The crew member responsible for the service

  - *{event.invariantService}*  - The invariant name of the service being changed

  - *{event.operation}*  - The type of service change (One of 'Activate', 'Deactivate', 'Pause', 'Resume', or 'Replace')

  - *{event.service}*  - The service being changed


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier service changed)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI carrier service changed carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier service changed carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier service changed carrier type name}* - The localized name.

  - *{TXT:EDDI carrier service changed crew}* - The crew member responsible for the service

  - *{TXT:EDDI carrier service changed invariant service}* - The invariant name of the service being changed

  - *{TXT:EDDI carrier service changed operation}* - The type of service change (One of 'Activate', 'Deactivate', 'Pause', 'Resume', or 'Replace')

  - *{TXT:EDDI carrier service changed service}* - The service being changed


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

