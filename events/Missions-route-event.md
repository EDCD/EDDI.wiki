Triggered when a missions route has been generated or updated.
When using this event in the [Speech responder](Speech-Responder) the information about this event is available under the `event` object.  The available variables are as follows


  * `routetype` Type of route query. 'expiring', 'farthest', 'most', 'nearest', 'route', or 'update'

  * `system` The destination system

  * `route` Delimited missions systems list, if applicable

  * `count` Count of missions, systems, or expiry seconds, depending on route type

  * `distance` The distance to the destination system

  * `routedistance` The remaining distance of the missions route, if applicable

  * `missionids` The mission ID(s) associated with the destination system, if applicable

To respond to this event in VoiceAttack, create a command entitled ((EDDI missions route)). The event information can be accessed using the following VoiceAttack variables


  * `{DEC:EDDI missions route count}` Count of missions, systems, or expiry seconds, depending on route type
  * `{DEC:EDDI missions route distance}` The distance to the destination system
  * `{TXT:EDDI missions route route}` Delimited missions systems list, if applicable
  * `{DEC:EDDI missions route routedistance}` The remaining distance of the missions route, if applicable
  * `{TXT:EDDI missions route routetype}` Type of route query. 'expiring', 'farthest', 'most', 'nearest', 'route', or 'update'
  * `{TXT:EDDI missions route system}` The destination system

