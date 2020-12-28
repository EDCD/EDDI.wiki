Triggered when a route has been generated or updated.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `routetype` Type of route query

  * `system` The destination system

  * `station` The destination station, if applicable

  * `route` Delimited systems list, if applicable

  * `count` Count of missions, systems, or expiry seconds, depending on route type

  * `distance` The distance to the destination system

  * `routedistance` The remaining distance of the missions route, if applicable

  * `missionids` The mission ID(s) associated with the destination system, if applicable

To respond to this event in VoiceAttack, create a command entitled ((EDDI route details)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI route details count}` Count of missions, systems, or expiry seconds, depending on route type
  * `{DEC:EDDI route details distance}` The distance to the destination system
  * `{TXT:EDDI route details route}` Delimited systems list, if applicable
  * `{DEC:EDDI route details routedistance}` The remaining distance of the missions route, if applicable
  * `{TXT:EDDI route details routetype}` Type of route query
  * `{TXT:EDDI route details station}` The destination station, if applicable
  * `{TXT:EDDI route details system}` The destination system


For more details on VoiceAttack integration, see https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration.

