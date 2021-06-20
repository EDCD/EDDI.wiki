Triggered when a mission is redirected.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.missionid}*  - The ID of the mission

  - *{event.name}*  - The name of the mission

  - *{event.newdestinationstation}*  - The new destination station for the mission

  - *{event.newdestinationsystem}*  - The new destination system for the mission

  - *{event.olddestinationstation}*  - The old destination station for the mission

  - *{event.olddestinationsystem}*  - The old destination system for the mission


To respond to this event in VoiceAttack, create a command entitled ((EDDI mission redirected)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI mission redirected missionid}*  - The ID of the mission

  - *{TXT:EDDI mission redirected name}*  - The name of the mission

  - *{TXT:EDDI mission redirected newdestinationstation}*  - The new destination station for the mission

  - *{TXT:EDDI mission redirected newdestinationsystem}*  - The new destination system for the mission

  - *{TXT:EDDI mission redirected olddestinationstation}*  - The old destination station for the mission

  - *{TXT:EDDI mission redirected olddestinationsystem}*  - The old destination system for the mission


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

