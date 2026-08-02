Triggered when changing the docking permission criteria at your fleet carrier.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.allowNotorious}*  - True if docking access may be granted to notorious commanders

  - *{event.carrierID}*  - The carrier's numeric ID

  - *{event.carrierType}*  - The carrier type (e.g. Fleet Carrier or Squadron Carrier), as an object with 'localizedName' and 'invariantName' properties

  - *{event.carrierType.invariantName}*  - The invariant English name.

  - *{event.carrierType.name}*  - The localized name.

  - *{event.dockingAccess}*  - The carrier's current docking access (one of one of 'all', 'squadronfriends', 'friends', or 'none')


To respond to this event in VoiceAttack, create a command entitled ((EDDI carrier docking permission)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{BOOL:EDDI carrier docking permission allow notorious}* - True if docking access may be granted to notorious commanders

  - *{DEC:EDDI carrier docking permission carrier id}* - The carrier's numeric ID

  - *{TXT:EDDI carrier docking permission carrier type invariant name}* - The invariant English name.

  - *{TXT:EDDI carrier docking permission carrier type name}* - The localized name.

  - *{TXT:EDDI carrier docking permission docking access}* - The carrier's current docking access (one of one of 'all', 'squadronfriends', 'friends', or 'none')


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

