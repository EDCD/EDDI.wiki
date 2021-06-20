Triggered when a route has been generated or updated.

When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows:


  - *{event.count}*  - Count of missions, systems, or expiry seconds, depending on route type

  - *{event.distance}*  - The distance to the destination system

  - *{event.missionids}*  - The mission ID(s) associated with the destination system, if applicable

  - *{event.route}*  - Delimited systems list, if applicable

  - *{event.routedistance}*  - The remaining distance of the missions route, if applicable

  - *{event.routetype}*  - Type of route query

  - *{event.station}*  - The destination station, if applicable

  - *{event.system}*  - The destination system


To respond to this event in VoiceAttack, create a command entitled ((EDDI route details)). VoiceAttack variables will be generated to allow you to access the event information.

The following VoiceAttack variables are available for this event:


  - *{DEC:EDDI route details count}*  - Count of missions, systems, or expiry seconds, depending on route type

  - *{DEC:EDDI route details distance}*  - The distance to the destination system

  - *{INT:EDDI route details missionids}*  - The mission ID(s) associated with the destination system, if applicable

  - *{TXT:EDDI route details route}*  - Delimited systems list, if applicable

  - *{DEC:EDDI route details routedistance}*  - The remaining distance of the missions route, if applicable

  - *{TXT:EDDI route details routetype}*  - Type of route query

  - *{TXT:EDDI route details station}*  - The destination station, if applicable

  - *{TXT:EDDI route details system}*  - The destination system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

