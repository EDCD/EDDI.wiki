Triggered when your rank with a squadron has changed.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.name}*  - The squadron name

  - *{event.newrank}*  - Your new squadron rank, as an object with properties 'rankID', 'invariantName', and 'localizedName'

  - *{event.newrank.invariantName}* 

  - *{event.newrank.localizedName}* 

  - *{event.newrank.rankID}* 

  - *{event.oldrank}*  - Your old squadron rank, as an object with properties 'rankID', 'invariantName', and 'localizedName'

  - *{event.oldrank.invariantName}* 

  - *{event.oldrank.localizedName}* 

  - *{event.oldrank.rankID}* 

  - *{event.squadronID}*  - The squadron's numeric ID


To respond to this event in VoiceAttack, create a command entitled ((EDDI squadron rank)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{TXT:EDDI squadron rank name}*  - The squadron name

  - *{INT:EDDI squadron rank newrank id}* 

  - *{TXT:EDDI squadron rank newrank invariant name}* 

  - *{TXT:EDDI squadron rank newrank localized name}* 

  - *{INT:EDDI squadron rank oldrank id}* 

  - *{TXT:EDDI squadron rank oldrank invariant name}* 

  - *{TXT:EDDI squadron rank oldrank localized name}* 

  - *{INT:EDDI squadron rank squadron id}*  - The squadron's numeric ID


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

